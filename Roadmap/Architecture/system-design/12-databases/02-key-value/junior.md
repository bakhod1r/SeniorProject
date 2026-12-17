# Key-Value Stores — Junior

A **key-value store** is the simplest possible database: you give it a key (a string), it gives you back a value (bytes it does not interpret). No tables, no columns, no joins, no query language — just `GET`, `SET`, `DELETE` at enormous speed. That radical simplicity is exactly what lets key-value stores serve millions of operations per second: it's the model behind your login session staying alive (Redis), Amazon's shopping cart surviving Black Friday (DynamoDB), and Kubernetes remembering its cluster state (etcd).

## Table of Contents

1. [The model: a giant dictionary](#1-the-model-a-giant-dictionary)
2. [Why so fast: what was given up](#2-why-so-fast-what-was-given-up)
3. [Where key-value stores sit in a system](#3-where-key-value-stores-sit-in-a-system)
4. [A request, staged: session storage](#4-a-request-staged-session-storage)
5. [The three famous representatives](#5-the-three-famous-representatives)
6. [Key design: the one skill that matters](#6-key-design-the-one-skill-that-matters)
7. [Key-value vs relational](#7-key-value-vs-relational)
8. [Common mistakes at this level](#8-common-mistakes-at-this-level)
9. [Key takeaways](#9-key-takeaways)

---

## 1. The model: a giant dictionary

Every programming language has this data structure: a hash map / dictionary. A key-value store is that structure promoted to a network service — shared by all your app servers, surviving restarts (if persistent), and scaled across machines.

```text
SET  session:8f3a2c   {"user_id": 42, "logged_in_at": "2026-07-10T09:14:00Z"}
GET  session:8f3a2c   →  {"user_id": 42, ...}
DEL  session:8f3a2c
SET  cart:42          {"items": [{"sku": "A100", "qty": 2}]}    EX 604800   ← TTL: 7 days
```

Three properties define the model:

- **Access is by key only.** You can ask "give me `cart:42`". You cannot ask "give me all carts containing SKU A100" — the store never looks inside values.
- **Values are opaque.** JSON, a serialized object, an image thumbnail, a counter — the store doesn't care (Redis adds typed values like lists and hashes; the principle stands).
- **TTL (time-to-live)** is usually first-class: keys can expire automatically — perfect for sessions, caches, and rate-limit counters that *should* disappear.

## 2. Why so fast: what was given up

A relational database does heavy work per query: parse SQL, plan, check constraints, maintain secondary indexes, coordinate transactions. A key-value store skips all of it — a lookup is essentially one hash computation away, `O(1)`.

| Relational feature | Key-value equivalent | Consequence |
|---|---|---|
| SQL queries, JOINs | none — GET by key | App must know the key; relationships handled in app code |
| Secondary indexes | none (or limited add-ons) | Can't search by value contents |
| Multi-row ACID transactions | limited / single-key atomicity | Multi-key invariants are the app's problem |
| Enforced schema | none | Any bytes; app enforces structure |
| — | sub-millisecond latency, millions of ops/s, trivial horizontal scaling | The payoff |

This is the recurring lesson of the whole databases section, in its purest form: **capability traded for speed and scalability**. Keys hash cleanly across many nodes (each key lives on exactly one shard), which is why the model scales horizontally almost for free — see [Sharding & Partitioning](../12-sharding-and-partitioning/).

## 3. Where key-value stores sit in a system

Two distinct roles — worth keeping mentally separate from day one:

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer] --> App[App Servers]
    App -->|"role 1: cache / sessions / counters<br/>(Redis — RAM, disposable-ish)"| KV[(Redis)]
    App -->|"role 2: system of record<br/>(DynamoDB — durable, replicated)"| DDB[(DynamoDB)]
    App --> PG[(PostgreSQL)]
    KV -.->|on miss, fall back to| PG
    classDef kv fill:#e6f4ea,stroke:#34a853,stroke-width:2px;
    class KV,DDB kv;
```

- **Role 1 — speed layer** (most common): sessions, caches, rate-limit counters, leaderboards. Typically **Redis**, in RAM. Data is reconstructible or expendable; the relational DB behind it holds truth.
- **Role 2 — primary store**: when access is *naturally* by key at huge scale (user profiles, carts, device state), a durable, replicated KV store like **DynamoDB** can be the system of record itself.

The junior trap is conflating the roles: putting must-not-lose data in cache-configured Redis, or treating DynamoDB like it's "just a cache."

## 4. A request, staged: session storage

Why sessions are the canonical use: every single page load needs the session (so it must be *fast*), it's always fetched by its ID (so key-only access is no limitation), and it expires naturally (TTL).

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as App Server (any of 20)
    participant R as Redis
    Note over B,R: LOGIN
    B->>A: POST /login (credentials)
    A->>R: SET session:8f3a2c {user_id:42} EX 1800
    A-->>B: Set-Cookie: sid=8f3a2c
    Note over B,R: EVERY SUBSEQUENT REQUEST
    B->>A: GET /orders (Cookie: sid=8f3a2c)
    A->>R: GET session:8f3a2c
    R-->>A: {user_id:42}  (~0.5 ms)
    A-->>B: page for user 42
    Note over R: 30 min idle → key expires itself.<br/>Any of the 20 app servers can serve the user —<br/>state lives in Redis, not in the server.
```

Note the architectural payoff in the last annotation: because session state is externalized to the KV store, app servers stay **stateless** and can be added, removed, or restarted freely — the foundation of horizontal app-tier scaling.

## 5. The three famous representatives

| | Redis | DynamoDB | etcd |
|---|---|---|---|
| Lives in | RAM (disk for recovery) | SSD, replicated across 3 AZs | Disk, Raft-replicated |
| Sweet spot | Caching, sessions, counters, queues, leaderboards | System of record at any scale, serverless apps | Small critical config: Kubernetes state, service discovery, locks |
| Latency | ~0.1–1 ms | single-digit ms | ms (consistency over speed) |
| Scaling | Redis Cluster (sharding) | Fully managed, effectively unlimited | Deliberately small (3–5 nodes) |
| Consistency stance | Fast first | Choose per-read: eventual or strong | Strongly consistent always |

The spread is the lesson: the *same data model* tuned for three different priorities — speed (Redis), durable scale (DynamoDB), correctness (etcd). Engine internals live in the [Redis roadmap](../../../Backend/redis/); etcd's consensus story in [Concurrency & Coordination](../../18-concurrency-coordination/).

## 6. Key design: the one skill that matters

With no query language, **the key naming scheme is your schema**. The universal convention: colon-separated namespaces with the ID inside.

```text
session:8f3a2c              one session
user:42:profile             profile of user 42
cart:42                     user 42's cart
rate:login:203.0.113.7      login-attempt counter per IP (with TTL)
leaderboard:2026-07:global  monthly leaderboard
```

Rules of thumb: always prefix by type (prevents collisions, enables per-type TTL policy and debugging); put every value the lookup needs *into* the key (you can never "search"); keep keys short but self-explanatory; never build a key from unbounded user input without sanitizing. If you catch yourself wishing you could query by something inside the value — that field belongs in the key, or you need a second "index" key (`email:alice@x.com → user_id 42`), or you need a different database.

## 7. Key-value vs relational

| Question | Key-value | Relational |
|---|---|---|
| "Get session 8f3a2c" | Perfect — O(1), sub-ms | Works, but overkill |
| "All orders of user 42, newest first" | Awkward (needs key-per-list design) | Natural — `WHERE ... ORDER BY` |
| "Orders > $100 in Berlin last month" | Impossible without full redesign | One query |
| Multi-record invariants (transfer money) | App's problem | ACID transaction |
| Millions of ops/sec | Natural | Expensive engineering |
| Schema changes | Nothing to change (app interprets) | Migrations, carefully |

Neither wins — they answer different questions, which is why most real systems run both (the [Polyglot Persistence](../19-polyglot-persistence/) pattern).

## 8. Common mistakes at this level

1. **Treating cache Redis as a database.** With `maxmemory` eviction on, Redis silently drops keys under memory pressure — by design. Must-not-lose data needs a durability-configured store.
2. **No TTL on transient keys.** Sessions/caches without expiry grow until memory is exhausted; then eviction (or worse, OOM) picks victims for you.
3. **Scanning keys in production.** `KEYS *` (and careless `SCAN` loops) on a big Redis blocks the single-threaded event loop — everyone's requests stall behind your debugging.
4. **Hot key by design.** Putting a global counter or one viral item's data behind a single key concentrates all traffic on one shard — see [Cache Stampede & Hot Keys](../../14-caching/08-cache-stampede-and-hot-keys/).
5. **Rebuilding relations in app code.** If you're doing five GETs and joining results by hand per request, the access pattern is telling you it's relational.

## 9. Key takeaways

- The model is a **network-shared dictionary**: GET/SET/DELETE by key, opaque values, TTL.
- Speed and horizontal scale come from what's *absent* — queries, joins, cross-key transactions, schema.
- Two roles: **speed layer** in front of a system of record (Redis) or **system of record itself** for naturally key-shaped data at scale (DynamoDB); etcd shows the same model tuned for correctness.
- Externalizing state (sessions) into a KV store is what keeps app servers **stateless**.
- **Key design is schema design.** If you need to look inside values, you need different keys — or a different database.

*Next step:* [Key-Value Stores — Middle](middle.md)
