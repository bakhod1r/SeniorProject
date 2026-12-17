# Key-Value Stores — Interview Questions

Key-value questions appear in two disguises: directly ("design a rate limiter", "how does DynamoDB scale?") and embedded in every system-design problem's caching and session layers. Interviewers probe whether you know what the model gives up, how atomicity works without transactions, and the distributed-systems classics the Dynamo paper planted here.

## Table of Contents

1. [Junior questions](#1-junior-questions)
2. [Middle questions](#2-middle-questions)
3. [Senior questions](#3-senior-questions)
4. [Professional / deep-dive questions](#4-professional--deep-dive-questions)
5. [Staff-level discussion prompts](#5-staff-level-discussion-prompts)
6. [Red flags interviewers watch for](#6-red-flags-interviewers-watch-for)

---

## 1. Junior questions

**Q1: What is a key-value store, and what can't it do?**
> A network-accessible dictionary: GET/SET/DELETE by key, values treated as opaque bytes, usually with TTL. It can't query by value contents, join, or (generally) span keys atomically — access is by key only. The absence of that machinery is why it's fast (O(1) lookups) and shards trivially.

**Q2: Why do we store sessions in Redis instead of app-server memory or PostgreSQL?**
> In-process memory breaks with >1 server (user bounces between servers, each with different state) and on restarts. PostgreSQL works but spends transaction/parse/plan machinery on a lookup that needs none of it. Redis gives sub-ms shared state with TTL for free — and externalizing sessions is what keeps app servers stateless and horizontally scalable.

**Q3: What is a TTL and why is it first-class in KV stores?**
> A per-key expiry. KV data is dominated by naturally transient state — sessions, caches, rate counters — that should disappear without a cleanup job. No TTL on transient keys is the classic "Redis is full" root cause.

**Q4: Redis vs DynamoDB vs etcd — same model, different jobs. Explain.**
> Same GET/PUT-by-key model, tuned for different priorities: Redis = RAM speed for caches/sessions/counters; DynamoDB = durable, managed, multi-AZ system of record at unlimited scale, single-digit-ms; etcd = small, strongly consistent (Raft) store for cluster config/locks — correctness over throughput. Picking among them is picking a priority, not a brand.

## 2. Middle questions

**Q5: Implement a distributed rate limiter — 100 req/min per API key, 20 app servers.**
> Shared counter in Redis, fixed window: key `rate:{apikey}:{minute}`, atomic `INCR`, `EXPIRE 60` when INCR returns 1, reject when count > 100. The atomicity of INCR is the whole answer — GET-then-SET has a race that leaks requests. Mention the window-edge burst (2× possible straddling a boundary) and the sliding-window sorted-set variant in Lua if the limit must be exact.

**Q6: Why is `SET key value NX EX 30` the building block of Redis locks? What do NX and EX each prevent?**
> NX = set only if absent — makes acquire atomic, exactly one winner (check-then-set is a race). EX = expiry — a crashed holder can't hold the lock forever. Follow-up worth volunteering: release must verify ownership (compare a random token in Lua before DEL), and async replication means a failover can lose the lock — so Redis locks are for efficiency, not for correctness-critical mutual exclusion.

**Q7: What's a hot key, and why doesn't adding shards help?**
> One key receiving disproportionate traffic (viral item, global config). A key lives on exactly one shard, so the skew concentrates on one node regardless of cluster size. Fixes: app-local micro-cache (1s TTL absorbs most spikes), replica reads, key duplication (`k:copy1..N`), or for counters, shard the counter and sum on read.

**Q8: Your Redis is configured with `allkeys-lru` and someone stored a job queue in it. What happens?**
> Under memory pressure Redis evicts *any* key by LRU — including queue entries. Jobs vanish silently. Lesson: cache and store contracts can't share an instance; eviction policy is per-instance config that must match the data's durability requirement.

**Q9: DynamoDB: what queries can a table with PK=`user_id`, SK=`created_at` serve efficiently, and what can't it?**
> Efficiently: get item by (user, time), and range queries within one user — "user X's items between dates, newest first" (Query on the sort key). Can't: "all items where status = 'failed'" across users — that's a full Scan unless you add a GSI keyed on status. Access patterns must be enumerated at design time; the schema is the query plan.

## 3. Senior questions

**Q10: Your cache cluster dies. What should happen, and what usually happens?**
> Should: apps fall through to the source with timeouts, request coalescing, and load shedding; the DB has (tested) headroom for cold-cache load; a warmer script repopulates hot keys. Usually: the DB collapses under the stampede because the cache silently became load-bearing and nobody load-tested the cold path. The senior artifact is the recurring cold-cache load test, not the runbook alone.

**Q11: Design the failover story for Redis-as-a-store and state the data-loss window honestly.**
> Sentinel/Cluster promotes the best replica; replication is async, so writes acked by the old primary but not yet replicated are discarded on rejoin — the window is typically ms, unbounded under load. Bound it with `min-replicas-to-write`/`max-lag` (isolated primary stops accepting writes — trades availability for bounded loss). If any lost write is catastrophic, Redis async replication is the wrong home: use WAIT/MemoryDB-class sync replication or DynamoDB. Saying "RPO 0" for async Redis is the wrong answer.

**Q12: When is DynamoDB the right system of record over PostgreSQL?**
> When access is genuinely key-shaped (point get/put, single-partition ranges), scale or spikiness exceeds comfortable single-primary relational capacity, and the team values zero ops enough to pay per-request and accept weak ad-hoc query ability plus deep lock-in. Wrong when the roadmap needs flexible queries/reporting on this data, or when multi-item invariants dominate. Show the boring alternative first: a well-indexed PostgreSQL point read is 1–3 ms — the KV move needs numbers, not vibes.

**Q13: How do you capacity-plan a Redis fleet?**
> Memory first: per-keyspace model (keys × (key+value+~64–90B overhead)), 30–50% headroom for fork copy-on-write during RDB/resharding, explicit `maxmemory`, fragmentation watched. Then throughput: ~100k simple ops/s/node CPU-bound, network-bound sooner with fat values (10KB × 25k ops ≈ 2 Gbps). Growth: bytes/day per prefix and TTL coverage. The cheapest capacity is usually an audit (no-TTL debris, oversized values), not nodes.

## 4. Professional / deep-dive questions

**Q14: State the R+W>N result and prove it. Then explain why it still isn't linearizability.**
> With N replicas, W write acks, R read consults: |R∩W| ≥ R+W−N ≥ 1, so some read-set member holds the latest acked write — version metadata surfaces it. But during a partially-applied write (on A, not yet B,C with N=3,R=W=2), reader{A,B} sees the new value while a *later* reader{B,C} sees the old — real-time order violated. Linearizability needs read-repair-before-return or write-rounds (ABD), or a consensus leader as the single serialization point (etcd).

**Q15: What does sloppy quorum + hinted handoff buy, and what does it break?**
> Buys write availability during failures: writes land on the next healthy nodes with a hint for redelivery to the home node. Breaks the quorum-intersection guarantee — the W acks may come from nodes no read quorum consults, so R+W>N no longer prevents stale reads. It's an availability device; consistency claims must drop to eventual while it's active.

**Q16: Compare LWW, vector clocks, and CRDTs for multi-master conflict resolution.**
> LWW: timestamps pick a winner — simple, provably lossy for concurrent writes, clock-skew-sensitive; fine for caches, wrong for carts. Vector clocks: characterize causality exactly — ancestors discarded safely, true concurrency surfaces as siblings the app must merge (Dynamo's cart union). CRDTs: state designed as a semilattice so merge is commutative/associative/idempotent — replicas converge automatically (strong eventual consistency), but expressible invariants are limited; nothing global like "balance ≥ 0" without coordination.

**Q17: Why is Redis single-threaded, and what queueing consequence follows?**
> Serialized execution gives every command atomicity with zero locking — the foundation of INCR/Lua correctness. Consequence: it's one M/M/1 server — latency ~1/(μ−λ) hockey-sticks near saturation, and a single O(N) command (KEYS, huge SMEMBERS) is head-of-line blocking for every queued client: heavy tails in service time become heavy tails in everyone's P99. Hence SLOWLOG discipline and horizontal scaling by keyspace (slots), never threads-per-keyspace.

**Q18: Why does consistent hashing use virtual nodes? Quantify.**
> Random node placement makes arc lengths exponential — the largest arc is Θ(log N/N), so one node owns ~log N× fair share. With v virtual nodes per server, a server's share is a sum of v arcs; concentration shrinks relative imbalance like O(1/√v) — v=100–256 brings it to a few percent, enables weighting heterogeneous hardware, and scatters a departing node's load across many successors instead of one neighbor.

## 5. Staff-level discussion prompts

**Q19: The org's shared Redis has 3,000 unregistered key prefixes and restarts are sev-1s. What went wrong and what do you install?**
> KV's viral adoption ran without governance: no keyspace ownership, cache/store contracts mixed on one instance, cache silently load-bearing. Install: prefix registry enforced by ACLs (unregistered = no write), two-contract classification with per-contract instances, per-team isolation via a paved-road module, recurring cold-cache load tests. Don't ban adoption speed — structure it.

**Q20: A team proposes moving the product catalog from PostgreSQL to DynamoDB "for scale." Interrogate it.**
> Demand numbers (current QPS, growth, working set) and the access-pattern list. Catalogs are usually read-heavy with *query-shaped* needs (filter by category/price/attributes) — key-shaping that means GSI sprawl or a search index anyway. Likely better: keep PostgreSQL as truth, add a cache for hot reads. Also surface the org costs: deepest lock-in in the category, new on-call skill set, a permanent consistency seam if PostgreSQL remains for anything. If their numbers genuinely show key-shaped access at scale, fine — write the ADR with the exit cost acknowledged.

**Q21: When would you approve running your own KV store instead of managed?**
> Almost never for differentiation — only when the managed premium across a large steady fleet exceeds the fully-loaded cost of the platform team that must exist anyway, or hard requirements (residency, extensions, kernel-level tuning) rule managed out. The Redis/Valkey licensing episode is the supporting argument for keeping code on the portable API surface so the decision stays reversible either way.

## 6. Red flags interviewers watch for

| Red flag | What it signals |
|---|---|
| GET-then-SET logic for counters/locks | Doesn't think in atomic operations — the core KV skill |
| "Redis is in-memory so it's not durable" (flat) | Doesn't know persistence modes or that durability is a *configured contract* |
| Sharding proposed as the hot-key fix | Confuses load skew with load volume |
| "R+W>N gives strong consistency," full stop | Has read the slide, not the counterexample |
| No fallback story when the cache dies | Hasn't operated one; designs load-bearing caches unknowingly |
| DynamoDB table design with no access-pattern list | Treats KV like relational with worse syntax |

*Next step:* back to the topic root — continue with [Document Databases](../03-document/junior.md).
