# Relational Databases (RDBMS) — Middle

At junior level you learned what tables, SQL, and ACID are. At middle level the question changes: **how do you use a relational database correctly when real traffic hits it?** This page covers the failure patterns that appear under load — missing indexes, N+1 queries, connection exhaustion, lock contention, replica lag — and the standard tools to diagnose and fix them.

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Reading a query plan with EXPLAIN](#2-reading-a-query-plan-with-explain)
3. [Indexes: the 100x lever](#3-indexes-the-100x-lever)
4. [The N+1 query problem](#4-the-n1-query-problem)
5. [Connections are scarce](#5-connections-are-scarce)
6. [Transactions under concurrency: locks and contention](#6-transactions-under-concurrency-locks-and-contention)
7. [Scaling reads: replicas and the lag problem](#7-scaling-reads-replicas-and-the-lag-problem)
8. [Schema design: normalize first](#8-schema-design-normalize-first)
9. [PostgreSQL vs MySQL in practice](#9-postgresql-vs-mysql-in-practice)
10. [Middle checklist](#10-middle-checklist)

---

## 1. Prerequisites

- Comfortable writing `JOIN`, `GROUP BY`, and multi-statement transactions.
- Has deployed an app backed by PostgreSQL or MySQL.
- Understands the buffer pool / disk distinction from [junior.md](junior.md).

## 2. Reading a query plan with EXPLAIN

Every slow-endpoint investigation starts the same way: take the query, ask the database how it plans to execute it.

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 10;
```

```text
-- Before adding an index (bad):
Limit (actual time=310.221..310.224 rows=10)
  -> Sort (actual time=310.219..310.221)
       -> Seq Scan on orders (actual time=0.011..287.410 rows=8_314_502)
            Filter: (customer_id = 42)
            Rows Removed by Filter: 8_314_192

-- After CREATE INDEX ON orders (customer_id, created_at DESC):
Limit (actual time=0.041..0.062 rows=10)
  -> Index Scan using orders_customer_created_idx on orders
       Index Cond: (customer_id = 42)
```

The vocabulary to recognize:

- **Seq Scan** (full table scan) — reads every row. Fine on tiny tables, fatal on big ones in a hot path.
- **Index Scan** — walks a B-tree to the matching rows directly.
- **Rows Removed by Filter** — work done and thrown away; a large number here screams "missing index."
- **actual time vs estimated rows** — when the planner's estimate is wildly off, statistics are stale (`ANALYZE` the table).

Rule of practice: **EXPLAIN ANALYZE every query that shows up in your slow-query log** (enable `log_min_duration_statement` in PostgreSQL / `slow_query_log` in MySQL — e.g., log everything over 100 ms).

## 3. Indexes: the 100x lever

An index is a sorted side-structure (almost always a **B-tree**) that lets the database jump to matching rows instead of scanning. Details live in [Indexing](../13-indexing/); what a middle engineer must know operationally:

- **Index the columns in your WHERE / JOIN / ORDER BY** — for real query shapes, not speculatively.
- **Composite index order matters.** `(customer_id, created_at)` serves `WHERE customer_id = ? ORDER BY created_at`, but not `WHERE created_at > ?` alone. Leftmost-prefix rule.
- **Indexes are not free.** Every `INSERT`/`UPDATE` must maintain every index; each one also consumes RAM in the buffer pool. A write-heavy table with 12 indexes is a self-inflicted wound.
- **The database ignores indexes it can't use.** `WHERE lower(email) = ?` can't use a plain index on `email` (needs an expression index); leading-wildcard `LIKE '%foo'` can't use a B-tree at all.

> 🎞️ **See it animated:** [B-Tree insert/search](https://www.cs.usfca.edu/~galles/visualization/BTree.html)

## 4. The N+1 query problem

The most common performance bug in ORM-backed applications:

```text
# 1 query to fetch 50 orders...
orders = Order.where(status: "open").limit(50)
# ...then 1 query PER ORDER inside the loop = 50 more queries
orders.each { |o| print o.customer.name }
```

51 round trips instead of 2. At 1 ms per round trip that's ~50 ms of pure latency — and it grows linearly with page size. The database is not slow; the access pattern is.

**Fix:** fetch the association in bulk — a `JOIN` or a second `IN` query (`SELECT * FROM customers WHERE id IN (...)`). Every ORM has an eager-loading facility (`includes` in ActiveRecord, `selectinload` in SQLAlchemy, `Include` in EF Core). Detection: log queries per request in development; a request issuing 50+ similar queries is N+1.

## 5. Connections are scarce

A PostgreSQL connection is a full OS **process** (MySQL: a thread) plus several MB of memory. Databases typically handle **hundreds** of connections well — not tens of thousands. Meanwhile your app tier autoscales: 40 app pods × 25 connections each = 1,000 connections, and the database drowns in connection overhead before it runs out of CPU for queries.

```mermaid
flowchart LR
    subgraph Apps [40 app pods × 25 conns]
      A1[pod] & A2[pod] & A3[...]
    end
    Apps -->|1000 connections| PB[PgBouncer<br/>connection pooler]
    PB -->|"~50 server connections"| DB[(PostgreSQL)]
    classDef db fill:#fce8e6,stroke:#ea4335,stroke-width:2px;
    class DB db;
```

Standard practice:

- **Pool inside the app** (every driver/framework has one) — reuse connections instead of opening per request (TCP + TLS + auth handshake costs 10–50 ms).
- **Pool in front of the database** (PgBouncer for PostgreSQL, ProxySQL for MySQL) when many app instances share one database — thousands of client connections multiplexed onto tens of server connections.
- Size pools deliberately, not "as high as possible" — a busy server does best with roughly a small multiple of its CPU cores actively executing. Full treatment in [Connection Pooling](../21-connection-pooling-pgbouncer-proxysql/).

## 6. Transactions under concurrency: locks and contention

Writes take **row locks** held until `COMMIT`. Under concurrency this produces three classic incidents:

**Lock queue behind a long transaction.** A transaction updates a popular row, then does something slow (calls an external API!) before committing. Every other transaction touching that row queues up. Rule: **keep transactions short and never do network I/O inside one.**

**Deadlock.** Transaction A locks row 1 then wants row 2; B locks row 2 then wants row 1. The database detects the cycle and kills one (`deadlock detected`). Fix: lock rows in a **consistent order** (e.g., always by ascending id), and keep transactions small. Retry the victim.

**Lost update.** Two requests read balance = 100, both compute 100 − 10, both write 90. One deduction vanished — no error raised. Fixes, from simplest up:

```sql
-- 1. Atomic in-place update (best when possible)
UPDATE accounts SET balance = balance - 10 WHERE id = 1 AND balance >= 10;

-- 2. Pessimistic: lock the row while you compute
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;

-- 3. Optimistic: version column; retry when someone beat you
UPDATE accounts SET balance = 90, version = 8
WHERE id = 1 AND version = 7;   -- 0 rows updated → conflict → retry
```

The staged view of the lost update — and why `FOR UPDATE` fixes it:

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Txn A
    participant DB as Database
    participant T2 as Txn B
    Note over T1,T2: WITHOUT locking — lost update
    T1->>DB: SELECT balance (=100)
    T2->>DB: SELECT balance (=100)
    T1->>DB: UPDATE balance = 90, COMMIT
    T2->>DB: UPDATE balance = 90, COMMIT
    Note over DB: A's deduction is silently gone
    Note over T1,T2: WITH SELECT ... FOR UPDATE
    T1->>DB: SELECT ... FOR UPDATE (locks row, =100)
    T2->>DB: SELECT ... FOR UPDATE (blocks, waits)
    T1->>DB: UPDATE balance = 90, COMMIT
    DB-->>T2: lock granted, reads 90
    T2->>DB: UPDATE balance = 80, COMMIT
```

Isolation levels (why reads don't block writes in PostgreSQL, what `REPEATABLE READ` changes) are covered in depth in [Transactions & Isolation](../14-transactions-and-isolation/).

## 7. Scaling reads: replicas and the lag problem

Most OLTP workloads are read-heavy (10:1 or more). The standard first scaling move: **read replicas** — copies of the primary that receive its changes asynchronously and serve `SELECT`s.

```mermaid
flowchart LR
    App[App Servers] -->|writes| P[(Primary)]
    App -->|reads| R1[(Replica 1)]
    App -->|reads| R2[(Replica 2)]
    P -.->|async replication<br/>lag: ms … seconds| R1
    P -.->|async| R2
    classDef db fill:#fce8e6,stroke:#ea4335,stroke-width:2px;
    class P,R1,R2 db;
```

The catch is **replication lag**: a replica is typically milliseconds behind, but seconds or worse under load. The classic bug: user saves a profile (write → primary), the next page load reads it (read → replica), and the change appears "lost." Standard mitigations:

- **Read-your-writes routing:** after a user writes, route that user's reads to the primary for a few seconds (or until the replica has caught up to the write's log position).
- **Pin critical reads to the primary** (checkout, balances); send tolerant reads (feeds, search pages) to replicas.
- **Monitor lag** and stop routing to replicas that fall too far behind.

Full topology discussion (sync vs async, failover) in [Replication](../11-replication/).

## 8. Schema design: normalize first

**Normalization** means structuring tables so each fact is stored exactly once. The working rules of thumb (formal normal forms come at professional level):

- Every table has a primary key; every column depends on that key, not on another non-key column.
- Repeating groups become child tables (`order_items`, not `item1, item2, item3` columns).
- Don't store what you can derive — with exceptions you make *consciously*.

Denormalize (copy or precompute data) only when a measured read pattern demands it, and treat it as a cache you must keep consistent — see [Denormalization](../15-denormalization/). Two consciously-accepted examples: storing `orders.total` (the price at purchase time is a historical fact, not duplication) versus caching `customers.order_count` (true duplication — must be maintained by trigger or app logic).

Use the right types (`timestamptz` not varchar; `numeric` for money, never float), and add `NOT NULL` + `CHECK` constraints — cheap insurance that bad data never enters.

## 9. PostgreSQL vs MySQL in practice

| Aspect | PostgreSQL | MySQL (InnoDB) |
|---|---|---|
| Reputation | Feature-rich, standards-strict | Simple, ubiquitous, battle-tested at web scale |
| Advanced types | JSONB, arrays, ranges, PostGIS, full-text | JSON (less indexable), spatial OK |
| Indexes | B-tree, GIN, GiST, BRIN, partial, expression | B-tree, full-text, spatial |
| Replication default | Physical WAL streaming | Logical binlog (row-based) |
| Connections | Process per connection → pooler needed sooner | Thread per connection → cheaper |
| Typical pick when | Complex queries, rich types, extensions | Massive simple OLTP, existing MySQL ops expertise |

Both are excellent; team experience and operational tooling usually matter more than feature deltas. What matters at middle level is knowing **your** engine's tools: `pg_stat_statements` / `performance_schema`, the slow-query log, and `EXPLAIN`.

## 10. Middle checklist

- [ ] Slow-query log enabled; every query > 100 ms explained and either indexed or rewritten.
- [ ] No N+1s: queries-per-request tracked; associations eager-loaded.
- [ ] Connection pooling configured at the app; PgBouncer/ProxySQL when app instances × pool size approaches DB limits.
- [ ] Transactions are short; no external calls inside; deadlock retries implemented.
- [ ] Read/write split with an explicit answer for replication lag (read-your-writes or primary-pinning).
- [ ] Schema normalized; constraints (`NOT NULL`, FKs, `CHECK`) declared; money in `numeric`.

*Next step:* [Relational Databases — Senior](senior.md)
