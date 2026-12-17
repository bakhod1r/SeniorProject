# Key-Value Stores — Senior

At senior level you own key-value infrastructure that other teams build on: the Redis fleet behind every product's sessions and caches, or the DynamoDB tables holding the company's carts and profiles. Ownership means SLOs that distinguish cache from store, topology choices (replication, clustering, failover) made with eyes open, capacity and cost models, and runbooks for the ways KV systems actually fail — which are different from how relational systems fail.

## Table of Contents

1. [What you own](#1-what-you-own)
2. [The two contracts: cache SLO vs store SLO](#2-the-two-contracts-cache-slo-vs-store-slo)
3. [Redis topology decisions](#3-redis-topology-decisions)
4. [Failover and what it loses](#4-failover-and-what-it-loses)
5. [Capacity planning: memory is the budget](#5-capacity-planning-memory-is-the-budget)
6. [DynamoDB ownership: cost model and table design reviews](#6-dynamodb-ownership-cost-model-and-table-design-reviews)
7. [Choosing the engine](#7-choosing-the-engine)
8. [Runbook: top KV incidents](#8-runbook-top-kv-incidents)
9. [Senior checklist](#9-senior-checklist)

---

## 1. What you own

- **The availability contract** — and its honest fine print: what happens to callers when the KV layer is degraded (see §2).
- **Topology** — standalone vs Sentinel vs Cluster (Redis); on-demand vs provisioned (DynamoDB); the failover story and its data-loss window.
- **Capacity** — memory headroom, eviction behavior, shard counts, and the cost curve.
- **Blast-radius policy** — which teams/workloads share which instances; cache/store isolation.
- **Runbooks** — for stampedes, hot keys, full memory, failovers, and poisoned caches.

## 2. The two contracts: cache SLO vs store SLO

The single most important senior act for KV infrastructure: write **two different SLOs** and force every dataset into one of them.

```text
CACHE contract (Redis as speed layer):
  Latency:      P99 ≤ 2 ms (GET, in-region)
  Availability: 99.9% — BUT the app contract is "degrade, don't fail":
                on miss/timeout, fall through to source with a request budget
  Durability:   NONE. Any key may vanish (eviction, restart, failover).
  Corollary:    a Redis outage must be a latency event, not an outage.
                → enforced by load-testing the cold-cache path (§8.1)

STORE contract (DynamoDB / persistent Redis as system of record):
  Latency:      P99 ≤ 10 ms
  Availability: 99.99% (writes) — no fallback exists; this IS the source
  Durability:   RPO 0 (DynamoDB) / ≤ 1 s AOF (Redis) — written down
  Corollary:    capacity throttling = user-visible errors → alarms + retries
                with backoff + circuit breakers at every caller
```

Most KV incidents trace to a dataset silently living under the wrong contract — a job queue on a cache instance, or "temporary" flags that became load-bearing. Quarterly audit: for each keyspace prefix, *which contract, and does its instance's config match?*

## 3. Redis topology decisions

Three architectures, in order of operational weight — choose the lightest that meets the requirement:

| | Standalone + replica | Sentinel (HA) | Cluster (sharded) |
|---|---|---|---|
| Gives you | Manual failover target | Automatic failover, quorum-based | Horizontal capacity + HA |
| Keyspace | One node's RAM | One node's RAM | Sum of shards |
| Multi-key ops | All work | All work | Only same-slot (hash tags) |
| Client complexity | Trivial | Sentinel-aware discovery | Cluster-aware (MOVED redirects) |
| Right when | Dev, small caches | Data fits one box; HA needed | > 1 box of RAM or > 1 box of throughput |

The senior rule: **don't cluster for durability or availability — cluster for capacity.** If data fits comfortably in one node's RAM (with headroom, ~50%), Sentinel is operationally simpler and preserves full multi-key semantics. Go Cluster when memory or single-node throughput (~100k+ ops/s sustained, or network-bound payloads) demands sharding — and accept the cross-slot restrictions and client upgrade tax that come with it.

Also on this menu: **managed offerings** (ElastiCache, MemoryDB, Upstash…). Same calculus as [relational hosting](../01-relational-rdbms/senior.md#7-choosing-engine-and-hosting) — default to managed unless scale economics or control requirements say otherwise. MemoryDB-style products blur the cache/store line (Redis API, durable multi-AZ log) at a price closer to a database than a cache — decide by which §2 contract the data needs, then pay accordingly.

## 4. Failover and what it loses

Redis replication is **asynchronous**: the primary acks writes before replicas apply them. Automatic failover (Sentinel or Cluster) therefore has an inherent data-loss window — and one nastier failure shape worth pre-deciding:

```mermaid
stateDiagram-v2
    [*] --> Healthy: primary + 2 replicas, sentinels watching
    Healthy --> Suspected: sentinel quorum sees primary unresponsive (down-after-ms)
    Suspected --> Healthy: transient network blip
    Suspected --> Electing: quorum agrees → pick best replica (offset, priority)
    Electing --> Promoted: replica promoted; clients repointed via sentinels
    Promoted --> Healthy: old primary returns AS REPLICA of new one
    note right of Promoted
        Lost: writes acked by old primary
        but not yet replicated (async gap —
        typically ms, unbounded under load).
        Old primary's unreplicated tail is
        DISCARDED on rejoin.
    end note
    Healthy --> SplitBrain: network partition — old primary still serving stale clients
    SplitBrain --> Healthy: min-replicas-to-write starves isolated primary
```

Senior decisions to make *before* the first failover: (1) **bound the loss window** — `min-replicas-to-write 1` + `min-replicas-max-lag 10` makes an isolated primary stop accepting writes (trading availability for bounded loss); (2) **client behavior during the 5–30 s promotion** — cache users fall through to source (fine), store users need retry queues or graceful errors; (3) **is any lost write catastrophic?** If yes, that keyspace fails the cache contract — move it to DynamoDB/MemoryDB-class durability or accept and document the risk. Don't promise RPO 0 on async-replicated Redis; it isn't yours to promise.

## 5. Capacity planning: memory is the budget

Relational capacity planning watches CPU and I/O; Redis capacity planning watches **memory first**, because the failure mode at the limit is not slowness — it's eviction (cache) or write refusal (store), both correctness events.

```text
Model per keyspace:      keys × (avg key bytes + avg value bytes + ~64–90 B overhead)
                         (measure with MEMORY USAGE on samples; overhead is real:
                          10M tiny keys ≈ 1 GB before any values)
Fleet rules:
  RAM headroom ≥ 30–50%       — fork-based persistence (RDB/BGSAVE) and resharding
                                copy-on-write can nearly DOUBLE usage under write load
  maxmemory set explicitly    — never let the OS OOM-killer be your eviction policy
  Fragmentation ratio ~1.0–1.5 — above: activedefrag; way above: restart during window
  Throughput ceiling per node  — ~100k simple ops/s CPU-bound; big values network-bound
                                (10 KB values × 25k ops/s ≈ 2 Gbps — check the NIC first)
Growth watch: bytes/day per prefix, TTL coverage %, biggest-key trend
```

The quiet cost lever: **value encoding**. JSON → MessagePack/protobuf commonly halves memory; enabling compression for >1 KB values shifts cost from RAM (expensive) to CPU (cheap). At fleet scale this is real money — a 40% memory cut on a 50-node cache fleet is a budget line.

## 6. DynamoDB ownership: cost model and table design reviews

Owning DynamoDB is less about servers (there are none) and more about **reviewing table designs before they ship**, because design mistakes become invoices and throttles, not pages:

- **Review gate 1 — access-pattern list.** A table proposal without a written list of queries ("get cart by user", "orders by user by date range") is not reviewable. Every pattern must map to PK/SK or a GSI; anything mapping to `Scan` is rejected.
- **Review gate 2 — key cardinality and skew.** Partition key must have high cardinality and even traffic. `tenant_id` as PK with one whale tenant = designed-in hot partition → throttling. Fix at design time (composite keys, write sharding suffixes) — it's a migration later.
- **Review gate 3 — item size.** 400 KB is the hard cap, but cost scales at 4 KB (read) / 1 KB (write) granularity; a "just store the whole JSON blob" 60 KB item makes every read 15× the price of a 4 KB one. Large blobs go to S3 with a pointer.
- **Cost model to keep live:** on-demand (~$1.25/M writes, $0.25/M reads) vs provisioned (~4–7× cheaper at steady load, plus autoscaling lag risk). Rule: new/spiky → on-demand; steady & known → provisioned + autoscaling; revisit quarterly with actual usage. GSIs double-bill writes (every table write that touches indexed attributes writes the GSI too) — each GSI must earn its keep.

## 7. Choosing the engine

The decision tree a senior should be able to defend in review:

```text
Is the data evictable/reconstructible? ──yes──▶ Redis (cache contract)
        │ no                                     Memcached only for pure flat
        ▼                                        string caching at extreme
Is access naturally key-shaped                   multi-thread throughput
(point get/put, maybe sort-key ranges)?
        │ yes                        │ no → relational (12.1) / document (12.3)
        ▼
Need server-side structures/atomic ops
(counters, ZSETs, queues, locks)?
        │ yes → Redis persistent / MemoryDB     │ no
        ▼                                        ▼
Ops-free, unbounded scale, per-request     Strong consistency for small
pricing acceptable? → DynamoDB             critical config/locks? → etcd
                                           (never as a data store — it's a
                                            coordination service; keep it small)
```

The honest cross-check before leaving relational at all: PostgreSQL serves point reads at P99 ~1–3 ms and 50k+ QPS on decent hardware with a proper index. If the workload fits one relational box for years, adding a second datastore adds a second on-call domain, a second backup story, and a consistency seam between two systems (see [Polyglot Persistence](../19-polyglot-persistence/)) — make the numbers prove the need. The KV move is right when latency budgets are sub-ms (cache), when key-shaped traffic dwarfs relational capacity, or when the platform benefit (DynamoDB's zero-ops durability) beats the flexibility loss. Full framework: [Choosing a Database](../20-choosing-a-database/).

## 8. Runbook: top KV incidents

1. **Cache cluster down / cold** → the databases behind it take the full read load. *Prevention is architectural:* request coalescing, per-dependency timeouts, load-shedding at the source DB, and a load test of the cold-cache path. *During:* warm critical keys from a script, enable degraded mode (serve stale, disable expensive features). This is [Cache Stampede](../../14-caching/08-cache-stampede-and-hot-keys/) at fleet scale.
2. **Memory full** → cache: eviction storm, hit rate collapses; store: writes refused (`OOM command not allowed`). Diagnose growth (`INFO keyspace`, `--bigkeys`, TTL coverage by prefix); fix the leaking writer; scale as the buy-time move, not the fix.
3. **Hot key melting one shard** → per-node CPU/net skew, one shard's P99 spiking. `redis-cli --hotkeys` / MONITOR sampled; mitigate with app-local micro-cache (1 s TTL), key duplication, or replica reads while the owning team ships a fix.
4. **Failover data-loss dispute** → after promotion, a team reports missing writes. Pull replication offsets from logs to bound the window; reconcile from source of truth; if the data mattered, it was under the wrong contract (§2) — that's the real action item.
5. **Latency spike, single-threaded stall (Redis)** → look for slow commands in `SLOWLOG` (`KEYS`, huge `SMEMBERS`, O(N) Lua), AOF fsync stalls on saturated disk, or a fork (BGSAVE) on an overcommitted host. Kill the offender; ban the pattern in code review.
6. **DynamoDB throttling** → CloudWatch `ThrottledRequests` by table/index; distinguish table-wide under-provisioning (raise capacity / switch billing) from hot partition (contributor insights → key redesign or write sharding); verify caller backoff isn't retry-storming.

## 9. Senior checklist

- [ ] Every keyspace assigned to the cache or store contract; instance config (eviction, persistence, replication) matches; audited quarterly.
- [ ] Cold-cache/failover paths load-tested — a full cache loss is survivable, by test, not by hope.
- [ ] Redis topology is the lightest meeting requirements; loss window bounded and documented (`min-replicas-to-write`, measured promotion time).
- [ ] Memory model per keyspace with 30–50% headroom; fragmentation and biggest-key trends on dashboards.
- [ ] DynamoDB designs pass the three review gates (access patterns, key skew, item size); GSI and billing-mode costs revisited with real usage.
- [ ] Runbooks for the six incidents above; stampede and failover exercised in game days.
- [ ] Every "new datastore" proposal includes the boring alternative (existing relational/Redis) with numbers.

*Next step:* [Key-Value Stores — Professional](professional.md)
