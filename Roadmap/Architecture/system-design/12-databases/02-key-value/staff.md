# Key-Value Stores — Staff / Principal Level

> **Axis:** organizational scope & judgment — not deeper theory (that is [professional.md](professional.md)).
> The question here: how does key-value infrastructure behave as an org-wide platform over years — the caching estate nobody owns, the DynamoDB bill nobody predicted, the "temporary" Redis that became load-bearing — and where do you draw the lines?

## Table of Contents

1. [KV infrastructure is a platform, not a component](#1-kv-infrastructure-is-a-platform-not-a-component)
2. [The ownership model: shared fleet vs per-team](#2-the-ownership-model-shared-fleet-vs-per-team)
3. [Build vs buy across the KV estate](#3-build-vs-buy-across-the-kv-estate)
4. [Cost and unit economics: RAM is the expensive tier](#4-cost-and-unit-economics-ram-is-the-expensive-tier)
5. [Organizational failure modes of caching](#5-organizational-failure-modes-of-caching)
6. [Evolution and exit paths](#6-evolution-and-exit-paths)
7. [When NOT to use a key-value store](#7-when-not-to-use-a-key-value-store)
8. [Second-order consequences](#8-second-order-consequences)
9. [Staff checklist](#9-staff-checklist)

---

## 1. KV infrastructure is a platform, not a component

Redis and DynamoDB spread differently than relational databases. A relational DB is adopted deliberately, per service, with a schema review. KV stores spread **virally**: any engineer can `SET` a key in the shared Redis in an afternoon — no migration, no review, no registration. Two years later the org has thousands of key prefixes, dozens of implicit contracts, and a cache cluster whose restart is somehow a sev-1.

The staff insight: **the ease of adoption that makes KV valuable is exactly what makes it ungoverned.** Your job is not to slow adoption down to relational speed; it's to install the minimum structure that keeps virality survivable: keyspace registration (a prefix registry with owner, contract type, TTL policy), the two-contract discipline from [senior.md](senior.md) enforced at the platform level, and isolation boundaries so one team's mistake isn't everyone's incident.

## 2. The ownership model: shared fleet vs per-team

The central org-design decision for KV infrastructure, and the trade is Conway-shaped ([§37](../../37-sociotechnical-org-design/)):

| Model | Wins | Loses |
|---|---|---|
| **Shared clusters** (platform team owns big multi-tenant Redis) | Utilization, amortized ops expertise, one upgrade train | Blast radius (one team's O(N) command stalls everyone), noisy neighbors, "who owns key prefix X?" archaeology |
| **Per-team instances** (paved-road module; each service gets its own) | Isolation, clear ownership, config matches workload (cache vs store) | Fleet sprawl, per-instance headroom waste, N upgrade trains |
| **Managed per-team** (ElastiCache/DynamoDB via Terraform module) | Isolation + ops outsourced — the usual right answer | Cost premium, config drift across dozens of instances without a module discipline |

Staff position that ages well: **per-team isolation with a paved-road module, shared nothing between availability domains.** RAM is cheap relative to the incident where team A's `SMEMBERS` on a 10M-member set freezes team B's checkout sessions. The exception: very small orgs (< ~10 services), where one well-governed shared cluster with per-team ACLs (Redis 6+ ACLs, key-pattern-scoped) is defensible until it isn't.

The DynamoDB variant of the question is table-per-service vs shared tables — and there the answer is stricter: **never share a table across teams**; IAM boundaries, capacity isolation, and cost attribution all follow the table.

## 3. Build vs buy across the KV estate

```mermaid
flowchart TD
    A[Org-wide KV needs] --> B{Workload class}
    B -->|Evictable cache/sessions| C{Fleet spend?}
    C -->|"small (< ~$300k/yr)"| C1[Managed Redis per team<br/>ElastiCache/Valkey — default]
    C -->|"large + stable + platform team exists"| C2[Self-run on K8s/VMs<br/>only if premium > team cost]
    B -->|Durable system of record, key-shaped| D{Scale & ops appetite}
    D -->|"want zero ops, spiky, serverless"| D1[DynamoDB — pay per request]
    D -->|"huge steady scale, cost-driven"| D2[Self-run wide-column/KV<br/>ScyllaDB, Cassandra — see 12.4]
    B -->|Coordination: locks, config, discovery| E[etcd/ZooKeeper — NEVER build,<br/>NEVER extend into a data store]
    C1 & D1 --> F[Exit paths documented:<br/>Redis→Valkey/any Redis-API host<br/>DynamoDB→ hardest exit in the estate]
```

Two staff-level judgments embedded there:

- **The Redis-API layer is a commodity; treat it as one.** The 2024 licensing turbulence (Redis→proprietary licenses, the Valkey fork under the Linux Foundation) is a governance lesson: your exit option from any managed Redis is strong *precisely because* the API is standardized and multi-implemented. Keep application code on the common command surface (avoid vendor-specific modules where a portable alternative exists) and the option stays cheap.
- **DynamoDB is the deepest lock-in you can buy in this category** — not by API (there are shims) but by *design*: single-table designs, GSI semantics, capacity behavior, streams. Choose it with eyes open: the ops-free durability is genuinely excellent, and the exit is a rewrite-grade migration. That's an acceptable trade for many; it should be a *written* trade ([ADR](../../35-architecture-decision-making/)) either way.

Building your own KV store remains a near-automatic **no** — the survivors (RocksDB-based internal platforms at FAANG scale) were justified by fleet sizes that make the premium a nine-figure line. Your org's differentiation is almost certainly elsewhere.

## 4. Cost and unit economics: RAM is the expensive tier

KV economics are dominated by one fact: **DRAM costs ~20–50× SSD per GB and doesn't get cheaper on the same curve.** Staff-level cost work:

- **Audit what's *in* RAM.** Fleet-wide, the usual finding: 30–60% of cache memory is keys with no TTL that nothing reads (write-once-read-never debris), oversized JSON values, and "caches" of data whose source query takes 3 ms. The cheapest capacity project is a TTL-coverage and hit-ratio-per-prefix audit, not more nodes.
- **Price the hit ratio, not the cluster.** The unit metric that makes caching legible to finance: *cost per avoided origin read* vs *cost of the origin read* (DB capacity + latency SLO impact). A cache prefix with a 12% hit ratio is usually negative-value — it pays RAM prices to save nothing, while adding an invalidation bug surface.
- **Tiering exists now; use it deliberately.** Redis-flavored tiered storage (RAM hot / SSD warm), or DynamoDB's Standard-IA table class (~60% cheaper storage, pricier access) — right for the long tail; wrong for hot sets. The staff move is making tier placement a *policy* attached to keyspace registration, not a per-team improvisation.
- **DynamoDB bill mechanics to keep in front of teams:** GSIs double writes; item size quantization (1 KB write units) makes fat items 10× the price; on-demand's convenience premium (~4–7× vs well-tuned provisioned) is a fine startup choice and a poor steady-state one. A quarterly "top 10 tables by spend, each with an owner and a sentence of justification" review catches most drift.

## 5. Organizational failure modes of caching

The technical failure modes live in [senior.md](senior.md); these are the *organizational* ones — slower, quieter, more expensive:

- **The load-bearing cache.** A cache added in 2023 to absorb a traffic spike quietly becomes required: the database beneath was never rescaled, and now a cache flush is an outage. Nobody decided this; it accreted. Counter: the cold-cache load test as a *recurring platform requirement* (can each service survive its cache at 0% for N minutes?), not a one-time senior-level exercise.
- **Consistency debt by a thousand caches.** Each team caching the same entity (user profile) with its own TTL and invalidation creates org-wide "which value is true right now?" incidents that no single team can debug. Counter: shared entities get *one* owning service that publishes invalidations (or short uniform TTLs by policy); ad-hoc caching of another team's data is the KV version of reaching into another team's database ([12.1 staff §5](../01-relational-rdbms/staff.md)).
- **The unowned keyspace.** Prefix archaeology during an incident ("what is `tmp:v2:usr:*` and can I flush it?") is a governance failure with a cheap fix: registration at write time, enforced by ACL patterns — unregistered prefixes simply don't get write permission.

## 6. Evolution and exit paths

The 10×-question ([12.1 staff §6](../01-relational-rdbms/staff.md)) applied to KV:

```text
Pressure                        → Path
Cache fleet RAM growth          → TTL/value audits → tiering → cluster scale-out
                                  (weeks; cheap; do audits FIRST)
Redis-as-store outgrowing box   → Cluster (slot resharding, online) — or admit it
                                  became a system of record and belongs in
                                  DynamoDB/wide-column with real durability
Relational offload demand       → the healthy direction: sessions/counters/carts
("can we move X to KV?")          out of PostgreSQL as it approaches ceilings —
                                  each move needs the two-contract classification
DynamoDB cost or model ceiling  → provisioned tuning → table-class tiering →
                                  redesign (single-table, S3 offload) →
                                  wide-column self-run (12.4) as the priced exit
Coordination store under load   → etcd is NOT on this ladder: if etcd is a
                                  bottleneck, someone is using it as a database —
                                  fix the abuse, never "scale etcd"
```

The reversibility ranking worth keeping in heads: **cache Redis** (trivially replaceable — it's evictable by contract) → **Redis-as-store** (migration with dual-write, weeks) → **DynamoDB** (rewrite-grade). Teams should burn reversibility in that order and know when they're crossing a line.

## 7. When NOT to use a key-value store

- **When the access pattern needs queries you haven't precomputed.** If the roadmap shows filtering, aggregation, ad-hoc reporting, or joins on this data within a year, key-shaping it now means either a second query store later (CDC pipeline, consistency seam) or key-schema contortions. Relational ([12.1](../01-relational-rdbms/)) or document ([12.3](../03-document/)) is the honest default.
- **When invariants span keys.** Balances, inventory, anything where two keys must change together correctly under concurrency — single-key atomicity plus retries is not a transaction. That's relational territory, or carefully scoped DynamoDB transactions at 2× cost.
- **When it's actually a coordination problem.** Teams reach for Redis locks/queues because Redis is *there*. Distributed locks on async-replicated Redis have real failure modes (see [18-concurrency-coordination](../../18-concurrency-coordination/)); durable queues deserve a queue ([§16](../../16-asynchronism/)). "It was already in our stack" is how KV stores accrete responsibilities they can't honor.
- **When the dataset is small and cold.** A 2 GB, 50-QPS lookup table does not need ElastiCache in three environments; it needs a table with an index — or a file.

The symmetric over-engineering check: don't let this section talk anyone *out of* the boring win. Sessions in PostgreSQL at 20k RPS is also a mistake — the two-contract framework, not ideology, decides.

## 8. Second-order consequences

- **Latency expectations ratchet.** Once product teams taste 1 ms reads, designs assume them; features get built that are only possible cache-warm. The org has silently coupled UX to cache health — which is why §5's cold-cache requirement is a *product* requirement, not an infra nicety.
- **Skill-set bifurcation.** Heavy DynamoDB adoption produces engineers fluent in single-table design and IAM but rusty on SQL and transactions; the next relational system inherits that gap. Balance in hiring loops and design reviews.
- **The consistency seam becomes permanent.** Every KV store fronting a relational source of truth adds an invalidation protocol the org maintains forever; the total org-wide count of such seams is a real (unmeasured) complexity budget. Track it: a registry of "cached entity → invalidation mechanism → owner" is one page that saves incident-weeks.
- **Metrics to watch for the platform going wrong:** TTL coverage % (falling = debris accumulating), cold-cache test pass rate, count of unregistered prefixes, DynamoDB spend per active user (rising without feature cause = design drift), and incidents-with-cache-in-the-chain per quarter.

## 9. Staff checklist

- [ ] Keyspace registry exists (prefix → owner, contract, TTL policy), enforced by ACLs, audited quarterly.
- [ ] Two-contract discipline (cache vs store) is platform policy; instance configs derive from the contract, not from defaults.
- [ ] Isolation model decided and written: per-team instances via paved-road module; no cross-team shared availability domains.
- [ ] Cold-cache survivability is a recurring, automated requirement for every caching service.
- [ ] Cost reviews: RAM audit (TTL coverage, hit ratio per prefix) and DynamoDB top-spend table review, quarterly, with owners named.
- [ ] Lock-in ledger: what's on the portable Redis surface vs vendor-specific; DynamoDB adoptions carry an ADR acknowledging the exit cost.
- [ ] etcd/ZooKeeper scoped to coordination only, with size/QPS guardrails alerting on database-shaped abuse.

*Next step:* this is the top tier — revisit [interview.md](interview.md) and apply at portfolio scale.
