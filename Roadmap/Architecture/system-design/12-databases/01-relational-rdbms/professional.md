# Relational Databases (RDBMS) — Theory and Formal Foundations

This page goes beneath the operational surface: the relational model as algebra, what serializability formally means and how MVCC implements (and slightly bends) it, how write-ahead logging makes crash recovery provable, how the query optimizer estimates cost, and the B-tree math behind "why is a point read 3 page accesses." The goal is to reason about a relational engine from first principles rather than folklore.

## Table of Contents

1. [The relational model as algebra](#1-the-relational-model-as-algebra)
2. [Normal forms, formally](#2-normal-forms-formally)
3. [Serializability theory](#3-serializability-theory)
4. [MVCC: reads without read locks](#4-mvcc-reads-without-read-locks)
5. [Snapshot isolation and write skew](#5-snapshot-isolation-and-write-skew)
6. [WAL and crash recovery](#6-wal-and-crash-recovery)
7. [B-tree math and the cost of a read](#7-b-tree-math-and-the-cost-of-a-read)
8. [The query optimizer's cost model](#8-the-query-optimizers-cost-model)
9. [Capacity math: utilization and latency](#9-capacity-math-utilization-and-latency)

---

## 1. The relational model as algebra

Codd's 1970 insight: treat data as **relations** (sets of tuples) and queries as **algebra over relations** — operators that take relations and return relations, hence compose arbitrarily.

```text
σ (selection)   σ_{city='Berlin'}(customers)        — filter rows      → WHERE
π (projection)  π_{name,city}(customers)            — choose columns   → SELECT list
⋈ (join)        customers ⋈_{c.id=o.customer_id} orders                → JOIN
∪, ∩, −         set union / intersection / difference                  → UNION, INTERSECT, EXCEPT
γ (grouping)    γ_{city, SUM(total)}(...)           — aggregation      → GROUP BY
```

Why this matters practically: **closure** (every operator's output is a relation) is what lets the optimizer rewrite queries. `σ_{p}(A ⋈ B) = σ_{p}(A) ⋈ B` when predicate `p` touches only A's columns — that identity *is* "predicate pushdown." Join reordering is legal because ⋈ is commutative and associative. SQL is declarative precisely because the algebra gives the engine a space of provably-equivalent plans to search.

## 2. Normal forms, formally

Normalization is defined through **functional dependencies (FDs)**: `X → Y` means tuples agreeing on attribute set X must agree on Y.

| Form | Requirement | Anomaly it kills |
|---|---|---|
| 1NF | Atomic values, no repeating groups | — (baseline) |
| 2NF | No partial dependency: non-key attributes depend on the *whole* candidate key | Update anomaly for composite keys |
| 3NF | No transitive dependency: non-key → non-key | `order → customer_id → customer_city` stored on the order drifts |
| BCNF | For every nontrivial FD `X → Y`, X is a superkey | The residual 3NF corner cases |

The theorem worth knowing: **decomposition into BCNF is always possible losslessly (joins reconstruct the original exactly), but not always dependency-preservingly** — sometimes you must choose between BCNF and keeping every FD enforceable within a single table. 3NF is the strongest form that guarantees both, which is why "3NF, then deviate consciously" is the standard engineering position. Denormalization ([12.15](../15-denormalization/)) is the deliberate reintroduction of an FD violation with an accepted maintenance obligation.

## 3. Serializability theory

**Correctness definition:** a concurrent execution (schedule) of transactions is **serializable** if its outcome equals *some* serial (one-at-a-time) execution of the same transactions. This is the gold standard "I" in ACID.

The analytical tool is the **conflict graph**: nodes are transactions; draw edge Ti → Tj when an operation of Ti conflicts with (reads/writes the same object as, at least one being a write) and precedes an operation of Tj.

> **Theorem (conflict serializability):** a schedule is conflict-serializable **iff** its conflict graph is acyclic. The topological order of the graph is the equivalent serial order.

```text
Schedule:  R1(x) W2(x) R2(y) W1(y)
Edges:     T1 → T2 (on x: R1 before W2),  T2 → T1 (on y: R2 before W1)
Cycle ⇒ not serializable — this is exactly the "write skew" shape (§5).
```

Two implementation families achieve serializability:

- **Two-phase locking (2PL):** every transaction acquires all locks before releasing any (growing phase, then shrinking phase). Provably produces only acyclic conflict graphs. Cost: reads block writes and vice versa; deadlocks are inherent and must be detected and broken.
- **Optimistic / multi-version methods:** let transactions run against snapshots, detect dangerous conflict structures, abort one participant. PostgreSQL's `SERIALIZABLE` (SSI, Ports & Grittner 2012) does this: it tracks read-write antidependencies and aborts when it finds the dangerous double-antidependency pattern that could form a cycle — serializability without read locks, at the price of retry-on-abort.

Anomaly ↔ level matrix (ANSI levels as implemented by MVCC engines):

| Anomaly | Read Uncommitted | Read Committed | Repeatable Read / SI | Serializable |
|---|---|---|---|---|
| Dirty read | possible | — | — | — |
| Non-repeatable read | possible | possible | — | — |
| Phantom read | possible | possible | (blocked in PG's RR) | — |
| Lost update | possible | possible | aborted in PG RR | — |
| **Write skew** | possible | possible | **possible** | — |

## 4. MVCC: reads without read locks

**Multi-Version Concurrency Control** is the reason modern engines feel fast under mixed load: instead of updating rows in place and locking readers out, the engine keeps **multiple versions** of each row, and each transaction reads the versions visible to its **snapshot**.

PostgreSQL mechanics: every row version carries `xmin` (creating transaction id) and `xmax` (deleting/superseding transaction id). A snapshot records which transaction ids were committed at snapshot time; a version is visible iff `xmin` is committed-before-snapshot and `xmax` is absent or not-committed-before-snapshot. An `UPDATE` is physically an insert of a new version plus setting `xmax` on the old one.

```mermaid
sequenceDiagram
    autonumber
    participant R as Reader (snapshot @ t0)
    participant S as Storage (version chain)
    participant W as Writer (txn 105)
    Note over S: row: [v1 xmin=90, xmax=∅] balance=100
    R->>S: BEGIN; read row → sees v1 (100)
    W->>S: UPDATE balance=80 → writes v2 (xmin=105), sets v1.xmax=105
    Note over S: chain: v1 (100, xmax=105) → v2 (80)
    R->>S: read row again → still sees v1 (100): 105 ∉ snapshot
    W->>S: COMMIT
    R->>S: read again → STILL v1: snapshot fixed at t0 (repeatable read)
    Note over S: later: VACUUM removes v1 once no snapshot can see it
```

Consequences that look like trivia but are theory:

- **Readers never block writers; writers never block readers.** Only write-write conflicts block.
- **Garbage is intrinsic.** Dead versions accumulate; PostgreSQL's `VACUUM` reclaims them. A long-lived snapshot (idle-in-transaction connection, day-long analytics query) pins every version created since it began → **bloat** and, in extremis, transaction-id wraparound pressure. InnoDB's equivalent: undo-log purge lag ("history list length").
- **InnoDB inverts the layout** — newest version in place, older versions reconstructed from undo logs — different pathology (long rollbacks, purge lag), same theory.

## 5. Snapshot isolation and write skew

What PostgreSQL calls `REPEATABLE READ` is actually **snapshot isolation (SI)**: the whole transaction reads one consistent snapshot, and write-write conflicts on the same row cause the later transaction to abort ("first-committer-wins" — this eliminates the classic lost update).

SI is *almost* serializable. The residual anomaly is **write skew**: two transactions read overlapping data, make disjoint writes, and each invalidates the other's premise.

```text
Invariant: at least one doctor on call.  State: Alice ✓, Bob ✓ (both on call)
T1: read count of on-call doctors (=2) → take Alice off call
T2: read count of on-call doctors (=2) → take Bob off call
Both commit (disjoint rows ⇒ no write-write conflict under SI).
Result: zero doctors on call. Invariant broken — with no error raised.
```

Neither transaction wrote what the other read *of the rows themselves*, but each **read what the other wrote's premise** — the cycle of §3's conflict graph, made of read-write antidependencies. Fixes: `SERIALIZABLE` (SSI aborts one), explicit materialization of the constraint (`SELECT ... FOR UPDATE` on a token row, or a `CHECK`-enforced counter), or a unique constraint that makes the conflict a row conflict. Interview shorthand: **SI stops lost updates; it does not stop write skew.**

## 6. WAL and crash recovery

**Durability's mechanism.** The engine cannot flush every dirty data page at commit (random I/O, ruinous). Instead: **write-ahead logging** — before any change, its log record is appended (sequential I/O) to the WAL; at `COMMIT`, only the WAL is fsynced. Data pages are flushed lazily later.

The governing rule and the recovery algorithm (ARIES, Mohan et al. 1992 — the intellectual template for most engines):

```text
WAL rule: a data page may not be written to disk before the log records
          describing its changes are on disk.  (Log first. Always.)

Recovery after crash — three passes:
  1. ANALYSIS : scan log from last checkpoint → which txns active, which pages dirty
  2. REDO     : replay history forward — including changes of uncommitted txns —
                restoring the exact pre-crash page state ("repeating history")
  3. UNDO     : roll back the transactions that never committed, logging the
                undos (CLRs) so recovery itself is crash-safe (idempotent)
Correctness: every committed txn's effects survive (its log is on disk);
             no uncommitted effect survives (undone).  A + D, proven by induction
             over log sequence numbers (LSNs stamped on every page).
```

The same WAL stream is reused for **physical replication** (ship log to replicas — [12.11](../11-replication/)) and **PITR** (archive log; replay from a base backup to any point — [12.23](../23-backup-restore-and-pitr/)). One mechanism, three guarantees: durability, replication, recovery. Checkpoints exist purely to bound pass 2's length — hence the operational trade-off: frequent checkpoints = fast recovery but more I/O.

Tuning knob with a theorem behind it: `synchronous_commit = off` keeps atomicity and consistency but bounds RPO at ~wal_writer_delay — you lose *recent commits*, never *integrity*. Know exactly which guarantee each knob sells.

## 7. B-tree math and the cost of a read

A B-tree with fanout *f* (children per node) holding *N* keys has height ≈ log_f(N). Real fanout is large: a 16 KB page holding ~100–400 key/pointer pairs.

```text
N = 1,000,000,000 rows, f = 250:
  height = log₂₅₀(10⁹) ≈ 3.6  → 4 levels
  Point read = 4 page accesses; root + level 2 are effectively always in RAM
  → 1–2 actual disk reads worst case, 0 when hot.  This is why "billions of
  rows" is not scary by itself — with the right index, cost grows as log(N).
```

Range scans: descend once, then walk sibling-linked leaves — `O(log N + K)` for K results, and leaf order matches index order, which is why an index satisfying `ORDER BY` eliminates a sort. Contrast with the write side: every secondary index adds one B-tree maintenance per write, and random-key inserts (UUIDv4 primary keys) touch random leaves — poor locality versus sequential/monotonic keys. The LSM-tree alternative and its different read/write trade-off curve: [13.4 LSM vs B-Trees](../../13-storage-systems/04-lsm-trees-vs-b-trees/).

## 8. The query optimizer's cost model

The optimizer searches the space of equivalent plans (§1) and picks the cheapest under an I/O+CPU cost model fed by **statistics** (per-column histograms, distinct-value counts, most-common values — refreshed by `ANALYZE`).

```text
Selectivity estimation:
  WHERE status = 'x'      →  1/n_distinct, or histogram/MCV lookup
  WHERE a = ? AND b = ?   →  sel(a) × sel(b)  — INDEPENDENCE ASSUMED

Join methods and costs (R outer, S inner):
  Nested loop + index on S :  O(|R| × log|S|)  — wins for small R (OLTP point joins)
  Hash join                :  O(|R| + |S|)     — wins for large unsorted inputs
  Merge join               :  O(sort + |R|+|S|) — wins when inputs already sorted
```

The two systematic failure modes worth understanding formally:

- **Correlation breaks independence.** `WHERE city='Zurich' AND country='CH'` — the optimizer multiplies selectivities that aren't independent, underestimates rows by orders of magnitude, picks a nested loop, and the query melts. Fix: extended/multi-column statistics, or rewrite.
- **Estimates degrade through joins.** Errors compound multiplicatively per join; above ~5–6 joins, row estimates are often noise, and plan choice becomes luck. This is a principled argument for moderate query complexity in hot paths.

Reading `EXPLAIN ANALYZE`, the professional-grade signal is exactly this: **estimated rows vs actual rows**, node by node. A 1000× mismatch is the root cause; everything downstream is a symptom.

## 9. Capacity math: utilization and latency

The database is a queueing system; its latency curve is nonlinear in utilization ρ = λ/μ. For the M/M/1 approximation, mean wait Wq = ρ/(μ−λ):

```text
Server capable of 10,000 qps (μ), mean service 1 ms:
  ρ = 0.5 → wait 0.1 ms    ρ = 0.8 → 0.4 ms    ρ = 0.9 → 0.9 ms
  ρ = 0.95 → 1.9 ms        ρ = 0.99 → 9.9 ms   (≈ 100× service time)
```

The senior rule "keep sustained CPU under 70%" is this curve, not superstition. Two database-specific sharpenings: (1) **lock contention behaves like a server of capacity 1** — a hot row is a queue where μ is the inverse of transaction hold time, so halving transaction duration doubles hot-row throughput; (2) **the buffer pool converts the latency distribution into a mixture** — hit ratio h gives mean read cost `h·t_RAM + (1−h)·t_disk`; with t_disk ≈ 100× t_RAM, dropping h from 0.99 to 0.95 roughly *quintuples* mean read cost. Working-set-fits-in-RAM is a cliff, not a slope — plan capacity around the working set, not the dataset.

---

*Next step:* [Relational Databases — Staff](staff.md)
