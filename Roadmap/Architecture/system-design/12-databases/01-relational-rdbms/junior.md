# Relational Databases (RDBMS) — Junior

A **relational database** stores data in tables of rows and columns, connects those tables through keys, and lets you query them with SQL. It is the default storage engine of the software industry: when Instagram stores your account, when a bank records a transfer, when an online shop saves an order — the overwhelming majority of the time, a relational database like **PostgreSQL** or **MySQL** is doing the work. This page explains what the relational model is, why it has dominated for 50 years, and where it sits in a system.

## Table of Contents

1. [The problem: keeping data correct](#1-the-problem-keeping-data-correct)
2. [Tables, rows, and keys](#2-tables-rows-and-keys)
3. [SQL: asking questions about data](#3-sql-asking-questions-about-data)
4. [ACID: the four promises](#4-acid-the-four-promises)
5. [Where the database sits in a system](#5-where-the-database-sits-in-a-system)
6. [Life of a query: a staged view](#6-life-of-a-query-a-staged-view)
7. [Relational vs the alternatives](#7-relational-vs-the-alternatives)
8. [Common mistakes at this level](#8-common-mistakes-at-this-level)
9. [Key takeaways](#9-key-takeaways)

---

## 1. The problem: keeping data correct

Imagine building a small online shop with data stored in files or spreadsheets. Problems appear immediately:

- **Duplication drifts.** A customer's address is copied into every order file. She moves; you update one copy and miss three. Which one is true?
- **Partial writes corrupt state.** Charging a card and recording the order are two steps. The app crashes between them: money taken, no order saved.
- **Concurrent edits collide.** Two staff members edit the same inventory count at once; the last save silently overwrites the first.
- **Questions are painful.** "Total revenue by month for customers in Berlin" means writing a custom script that walks every file.

A relational database is a purpose-built server process that solves exactly these four problems: it removes duplication through **relations and keys**, groups steps into **transactions**, coordinates concurrent access with **isolation**, and answers arbitrary questions with **SQL**.

## 2. Tables, rows, and keys

The relational model (proposed by Edgar Codd at IBM in 1970) organizes data into **tables** (relations). Each table has typed **columns** and holds **rows** — one row per real-world thing.

```text
customers                          orders
+----+----------+------------+     +----+-------------+--------+------------+
| id | name     | city       |     | id | customer_id | total  | created_at |
+----+----------+------------+     +----+-------------+--------+------------+
| 1  | Aisha    | Berlin     |     | 10 | 1           | 49.90  | 2026-07-01 |
| 2  | Marco    | Milan      |     | 11 | 1           | 15.00  | 2026-07-03 |
+----+----------+------------+     | 12 | 2           | 120.50 | 2026-07-04 |
                                   +----+-------------+--------+------------+
```

Three kinds of keys hold the model together:

- **Primary key (PK)** — a column (or set of columns) that uniquely identifies each row. `customers.id` is a primary key: no two customers share it, and it is never empty.
- **Foreign key (FK)** — a column that references another table's primary key. `orders.customer_id` points at `customers.id`. The database *enforces* this: you cannot insert an order for customer 999 if no such customer exists, and you cannot delete a customer who still has orders (unless you say what should happen). This enforcement is called **referential integrity**.
- **Unique key** — any other column that must not repeat, like an email address.

Notice what duplication problem this solves: Aisha's city is stored **once**, in one row. Every order *references* her instead of copying her data. Update her city and every order instantly "sees" the new value — because there is only one value.

## 3. SQL: asking questions about data

**SQL** (Structured Query Language) is how you talk to a relational database. It is **declarative**: you describe *what* you want, not *how* to fetch it — the database figures out the how.

```sql
-- Total spent per customer in Berlin, biggest spender first
SELECT c.name, SUM(o.total) AS lifetime_spend
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE c.city = 'Berlin'
GROUP BY c.name
ORDER BY lifetime_spend DESC;
```

The `JOIN` is the signature move of the relational model: it recombines the data you deliberately split across tables. The four everyday statements are `SELECT` (read), `INSERT` (create), `UPDATE` (modify), and `DELETE` (remove) — together called **CRUD**.

Because SQL is a standard (with dialect differences), the skill transfers across PostgreSQL, MySQL, SQL Server, Oracle, and SQLite.

## 4. ACID: the four promises

Relational databases wrap work in **transactions** — groups of statements that succeed or fail as a unit — and back them with four guarantees, remembered as **ACID**:

| Promise | Meaning | Shop example |
|---|---|---|
| **A**tomicity | All statements in a transaction apply, or none do | Charge card + create order: never one without the other |
| **C**onsistency | Every transaction moves the DB from one valid state to another; constraints always hold | An order can never reference a customer that doesn't exist |
| **I**solation | Concurrent transactions don't see each other's half-finished work | Two staff editing inventory don't silently overwrite each other |
| **D**urability | Once committed, data survives a crash or power loss | The order is on disk before the app hears "success" |

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 'alice';
UPDATE accounts SET balance = balance + 100 WHERE id = 'bob';
COMMIT;   -- both updates become visible together, or neither does
```

If anything fails before `COMMIT`, the database **rolls back** — as if the transaction never started. This is the single biggest reason banks, shops, and booking systems reach for an RDBMS first.

## 5. Where the database sits in a system

The relational database is usually the **system of record** — the one component that must never lose or corrupt data. Everything else (app servers, caches, queues) can be restarted freely; the database is treated with far more care.

```mermaid
flowchart LR
    C[Browser / Mobile] --> LB[Load Balancer]
    LB --> A1[App Server 1]
    LB --> A2[App Server 2]
    A1 --> Cache[(Redis Cache)]
    A2 --> Cache
    A1 --> DB[(PostgreSQL<br/>system of record)]
    A2 --> DB
    classDef db fill:#fce8e6,stroke:#ea4335,stroke-width:2px;
    class DB db;
```

Two consequences of that position:

- App servers are **stateless** and scale by adding more; the database holds the state, so it scales differently (bigger machine, read replicas — later topics).
- The cache in front of it holds *copies* for speed; the database holds *truth*.

## 6. Life of a query: a staged view

What actually happens when your app runs that `SELECT`?

```mermaid
sequenceDiagram
    autonumber
    participant App as App Server
    participant P as Parser / Planner
    participant E as Executor
    participant B as Buffer Pool (RAM)
    participant D as Disk

    App->>P: SQL text over a connection
    P->>P: parse, validate, choose a plan<br/>(use index? which join order?)
    P->>E: execution plan
    E->>B: request needed pages
    alt page already cached
        B-->>E: page from RAM (fast)
    else page not in RAM
        B->>D: read page from disk
        D-->>B: page
        B-->>E: page (slower)
    end
    E-->>App: result rows
    Note over App,D: writes additionally go to a write-ahead log<br/>on disk before COMMIT returns — that's Durability
```

Two ideas worth remembering even at this level: the database keeps hot data in a RAM **buffer pool** (so repeated reads are fast), and it **plans** each query — a bad plan on a big table is the classic cause of a slow endpoint.

> 🎞️ **See it animated:** [B-Tree index operations](https://www.cs.usfca.edu/~galles/visualization/BTree.html) — the structure behind most relational indexes.

## 7. Relational vs the alternatives

| Aspect | Relational (PostgreSQL, MySQL) | Files / spreadsheets | Document store (MongoDB) | Key-value store (Redis) |
|---|---|---|---|---|
| Structure | Tables with enforced schema | None enforced | Flexible JSON documents | Opaque values by key |
| Relationships | First-class (FKs, JOINs) | Manual, error-prone | References resolved in app code | None |
| Multi-step safety | ACID transactions | None | Per-document (multi-doc costs extra) | Limited |
| Ad-hoc questions | Any SQL query | Custom scripts | Good within one collection | Only by key |
| Best at | Correctness + relationships | Tiny one-off data | Nested, evolving shapes | Speed on simple lookups |

The honest summary: **start with a relational database by default.** Reach for the alternatives when you have a specific reason (covered in [SQL vs NoSQL](../17-sql-vs-nosql/) and [Choosing a Database](../20-choosing-a-database/)) — not because SQL looks old-fashioned.

## 8. Common mistakes at this level

1. **Storing duplicated data instead of referencing it.** If you're copying a customer's name into every order row, you've recreated the spreadsheet problem inside a database.
2. **Skipping transactions for multi-step writes.** Two related `UPDATE`s without `BEGIN`/`COMMIT` will eventually be interrupted between them.
3. **Treating the DB as infinitely fast.** A query that scans a million rows works fine in development with 100 rows, then times out in production. (Indexes — a later topic — are the fix.)
4. **Putting business logic nowhere and constraints nowhere.** Declare `NOT NULL`, `UNIQUE`, and foreign keys; the database is the last line of defense against bad data.
5. **Confusing the cache with the database.** Redis losing data is an inconvenience; PostgreSQL losing data is a disaster. Only one of them is the system of record.

## 9. Key takeaways

- A relational database stores data in **tables linked by keys** and enforces that the links stay valid.
- **SQL** is declarative — you say what you want, the database plans how.
- **ACID transactions** make multi-step changes all-or-nothing, isolated, and crash-proof — the core reason RDBMS is the default for money, orders, and accounts.
- The RDBMS is the **system of record**: stateless app servers scale around it; caches copy it, never replace it.
- Representative engines: **PostgreSQL** and **MySQL** (open source, ubiquitous). Engine-specific internals live in the [PostgreSQL roadmap](../../../Backend/postgresql-dba/).

*Next step:* [Relational Databases — Middle](middle.md)
