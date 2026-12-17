# Key-Value Stores — Middle

Junior level established the model: a network dictionary, fast because it's simple. Middle level is about using it **correctly under production load**: choosing data structures beyond plain strings, keeping operations atomic under concurrency, surviving restarts, distributing keys across nodes, and not melting a shard with one hot key. Examples use Redis (the everyday workhorse) and DynamoDB (the managed-at-scale contrast).

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Beyond GET/SET: Redis data structures](#2-beyond-getset-redis-data-structures)
3. [Atomicity without transactions](#3-atomicity-without-transactions)
4. [Worked example: a correct rate limiter](#4-worked-example-a-correct-rate-limiter)
5. [Persistence: what survives a restart](#5-persistence-what-survives-a-restart)
6. [Distributing keys: hashing and rebalancing](#6-distributing-keys-hashing-and-rebalancing)
7. [Hot keys and big keys](#7-hot-keys-and-big-keys)
8. [DynamoDB in practice: capacity and access patterns](#8-dynamodb-in-practice-capacity-and-access-patterns)
9. [Middle checklist](#9-middle-checklist)

---

## 1. Prerequisites

- Has used Redis or Memcached for caching/sessions in a real app.
- Understands TTLs, key-naming conventions, and the cache-vs-store distinction from [junior.md](junior.md).
- Basic familiarity with [caching strategies](../../14-caching/) (cache-aside, write-through).

## 2. Beyond GET/SET: Redis data structures

Redis's real power is typed values with atomic server-side operations — they replace read-modify-write round trips (and their race conditions) with one command:

| Structure | Core ops | Canonical production use |
|---|---|---|
| String | `GET/SET/INCR/SETNX` | Cache entries, counters, distributed locks |
| Hash | `HSET/HGET/HINCRBY` | Object fields without serializing the whole object |
| List | `LPUSH/RPOP/BRPOP` | Lightweight work queues, recent-N feeds |
| Set | `SADD/SISMEMBER/SINTER` | Tags, unique visitors, "who liked this" |
| Sorted set | `ZADD/ZRANGE/ZRANK` | **Leaderboards**, priority queues, sliding-window rate limits |
| Streams | `XADD/XREADGROUP` | Append-only event log with consumer groups |
| HyperLogLog | `PFADD/PFCOUNT` | Unique counts over huge sets in 12 KB (±0.8% error) |

The design skill: **pick the structure whose atomic ops express your mutation**. Leaderboard = `ZINCRBY` (one command), not GET-sort-SET (three commands and a race). A million-member "did user X like post Y" = one `SISMEMBER`, not fetching a JSON array.

## 3. Atomicity without transactions

A KV store gives you **single-command atomicity** — every individual command is atomic (Redis executes commands one at a time on a single thread). What you *don't* get is relational-style multi-key transactions. The toolkit, in order of preference:

```text
1. One atomic command          INCR, HINCRBY, ZADD, SETNX, GETDEL …
   → covers 90% of needs; no race possible

2. Lua script (EVAL)           read + decide + write executed atomically
   → server-side; nothing interleaves; keep scripts tiny

3. MULTI/EXEC (+ WATCH)        queue commands, execute as a batch
   → atomic batch, but NO rollback; WATCH gives optimistic check-and-set

4. Redesign the keys           if you constantly need cross-key atomicity,
                               the data wants to live in one key (hash) —
                               or in a relational DB
```

The classic race this prevents — check-then-act:

```text
WRONG (two commands, race in between):        RIGHT (one atomic command):
  exists = GET lock:job42                       SET lock:job42 <owner> NX EX 30
  if not exists: SET lock:job42 me              → succeeds for exactly one caller,
  (two workers can both pass the check!)          with expiry so a crashed worker
                                                  can't hold the lock forever
```

`SET ... NX EX` (set-if-not-exists with TTL) is the building block of Redis locks. For when a *distributed* lock is actually safe to rely on — and when it isn't — see [Concurrency & Coordination](../../18-concurrency-coordination/).

## 4. Worked example: a correct rate limiter

Requirement: 100 requests/minute per API key, enforced across 20 app servers. Shared state → Redis. The naive and correct versions, staged:

```mermaid
sequenceDiagram
    autonumber
    participant W1 as App server 1
    participant R as Redis
    participant W2 as App server 2
    Note over W1,W2: NAIVE — GET, decide, SET (race)
    W1->>R: GET rate:key9 → 99
    W2->>R: GET rate:key9 → 99
    Note over W1,W2: both see 99 < 100 → both allow
    W1->>R: SET rate:key9 100
    W2->>R: SET rate:key9 100
    Note over R: 101st request slipped through
    Note over W1,W2: CORRECT — atomic INCR, expire on first hit
    W1->>R: INCR rate:key9:min1738 → 100  (allow)
    W2->>R: INCR rate:key9:min1738 → 101  (reject)
    W1->>R: EXPIRE rate:key9:min1738 60 (only when INCR returned 1)
```

```text
Fixed-window counter (above): one INCR per request — cheap, slight burst at
window edges (2× briefly possible when a burst straddles the boundary).
Sliding-window log: ZADD timestamp + ZREMRANGEBYSCORE + ZCARD in a Lua script —
exact, costs O(log n) and more memory. Choose by how hard your limit really is.
```

This tiny example carries the whole middle-level lesson: **the correctness unit is the atomic server-side operation**, and the window lives in the key name.

## 5. Persistence: what survives a restart

"Redis is in-memory" does not mean "Redis loses everything" — it means **you must choose** what a restart costs you:

| Mode | Mechanism | On crash you lose | Cost |
|---|---|---|---|
| None (pure cache) | — | Everything (by design) | Zero — right for evictable caches |
| RDB snapshots | Fork + dump every N min | Since last snapshot (minutes) | Fork memory spike, cheap files, fast restart |
| AOF `everysec` | Append each write; fsync 1/s | ≤ ~1 s of writes | Slightly slower writes, bigger files — **the usual choice** |
| AOF `always` | fsync every write | ~Nothing | Large write-latency hit; rarely worth it |
| RDB + AOF | Both (AOF wins on restore) | ≤ ~1 s | Standard for "Redis as a store" |

Two operational traps: **eviction policy interacts with persistence** — `maxmemory-policy allkeys-lru` on an instance also holding your job queue means the queue is evictable (isolate cache and store into separate instances with different policies); and **replication is not persistence** — a replica happily replicates a `FLUSHALL`.

DynamoDB contrast: durability is not your problem (synchronously replicated across 3 AZs before ack) — you trade for it with per-request cost and single-digit-ms (not sub-ms) latency.

## 6. Distributing keys: hashing and rebalancing

One node eventually can't hold the keyspace or its traffic. Keys shard naturally — each key lives on exactly one node — but *how* you map key → node decides what happens when nodes change:

```text
Naive:  node = hash(key) mod N        adding node N+1 remaps ~ALL keys
                                      → total cache wipeout / data shuffle
Consistent hashing: key & node hashed onto a ring; key belongs to next node
        clockwise; adding a node remaps only ~1/N of keys
        (DynamoDB-style; memcached clients; Cassandra)
Hash slots (Redis Cluster): 16,384 fixed slots; slot = CRC16(key) mod 16384;
        slots assigned to nodes in bulk; rebalancing = moving slot ranges
```

> 🎞️ **See it animated:** [Consistent hashing](https://www.toptal.com/big-data/consistent-hashing)

The application-visible consequence of sharding: **multi-key operations stop working across shards** (Redis Cluster rejects them unless keys share a slot — the `{user:42}` hash-tag trick forces co-location, at the price of concentrating that user's load). Design key schemas so operations that must be atomic together hash together. Full theory in [Sharding & Partitioning](../12-sharding-and-partitioning/).

## 7. Hot keys and big keys

The two pathologies that take down sharded KV clusters — both invisible at average-load level, both about *skew*:

**Hot key** — one key gets a disproportionate share of traffic (viral post, global config, celebrity profile). Sharding doesn't help: a key lives on one node, so one node melts while others idle. Mitigations, cheapest first: client/app-local cache with short TTL (even 1 s absorbs most of a viral spike); read replicas for the hot shard; key duplication (`config:copy1..N`, readers pick randomly — for read-mostly data); for hot *counters*, shard the counter itself (`counter:xx:1..8`, INCR one at random, SUM on read).

**Big key** — one key holding megabytes (a list with 10M entries, a hash with a million fields). Symptoms: latency spikes when it's read/written/expired/migrated (single-threaded Redis stalls; cluster resharding blocks). Fix: decompose (paginate lists into `feed:42:page:N`, split hashes by field range) and cap collection sizes in app code.

Detection beats cure: `redis-cli --hotkeys` / `--bigkeys`, per-key metrics in DynamoDB (CloudWatch contributor insights). Deep dive: [Cache Stampede & Hot Keys](../../14-caching/08-cache-stampede-and-hot-keys/).

## 8. DynamoDB in practice: capacity and access patterns

DynamoDB makes the KV disciplines explicit and billable — which makes it a great teacher:

- **You declare access patterns up front.** The primary key is `(partition key, optional sort key)`; queries are: get by PK, or range-scan the sort key *within* one PK. `user_id` + `order_date` supports "orders of user X, newest first" natively. Anything else needs a **GSI** (global secondary index — a maintained, eventually-consistent copy with its own key) or a full `Scan` (which is a bulk export, not a query — never in a hot path).
- **Capacity is metered per item-operation**: 1 RCU = one strongly consistent read/s up to 4 KB (eventual: half price), 1 WCU = one write/s up to 1 KB. Big items cost proportionally; a 40 KB item read costs 10 RCU. This pricing *is* the KV design guide: small items, key-shaped access.
- **Hot partitions are throttled, not melted.** Skewed keys → `ProvisionedThroughputExceededException` on that partition even with fleet-wide capacity to spare (adaptive capacity has limits). Same skew lesson as §7, enforced by the platform.
- **Consistency is a per-read choice**: eventual (default, cheaper) vs strongly consistent reads; single-item writes are atomic, and multi-item `TransactWriteItems` exists at 2× the capacity cost.

## 9. Middle checklist

- [ ] Every mutation uses an atomic command or Lua script — no GET-decide-SET races anywhere.
- [ ] Every transient key has a TTL; eviction policy chosen per instance; cache and store never share an instance.
- [ ] Persistence mode is a written decision (what does a restart cost?), not the default that happened to ship.
- [ ] Key schema documented; multi-key atomic ops co-located by design (hash tags / single partition).
- [ ] Hot-key and big-key detection in monitoring; collection sizes capped in app code.
- [ ] Pipelining/batching used for bulk operations — no chatty loops of single GETs (each round trip is ~0.5 ms; 1,000 sequential = 500 ms).
- [ ] DynamoDB tables designed from a written access-pattern list; no `Scan` in request paths.

*Next step:* [Key-Value Stores — Senior](senior.md)
