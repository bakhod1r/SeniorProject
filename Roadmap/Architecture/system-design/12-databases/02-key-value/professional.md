# Key-Value Stores — Theory and Formal Foundations

The KV model's simplicity makes it the cleanest laboratory for distributed-systems theory: almost every foundational idea — consistent hashing, quorum replication, vector clocks, tunable consistency, linearizability vs eventual consistency — was articulated in KV terms, most influentially in Amazon's **Dynamo paper (DeCandia et al., SOSP 2007)** and in the design of **etcd/Raft** at the opposite end of the spectrum. This page derives those results rather than reciting them.

## Table of Contents

1. [The abstraction and its complexity floor](#1-the-abstraction-and-its-complexity-floor)
2. [Consistent hashing, quantified](#2-consistent-hashing-quantified)
3. [Quorum replication: the R + W > N result](#3-quorum-replication-the-r--w--n-result)
4. [Why quorum intersection is not linearizability](#4-why-quorum-intersection-is-not-linearizability)
5. [Conflict resolution: LWW, vector clocks, CRDTs](#5-conflict-resolution-lww-vector-clocks-crdts)
6. [The consistency spectrum, staged](#6-the-consistency-spectrum-staged)
7. [Redis's single-threaded model, analyzed](#7-rediss-single-threaded-model-analyzed)
8. [PACELC classification of real KV systems](#8-pacelc-classification-of-real-kv-systems)

---

## 1. The abstraction and its complexity floor

A KV store implements the **dictionary ADT**: `put(k,v)`, `get(k)`, `delete(k)`. A hash table gives expected **O(1)** per operation — no comparison-sort lower bound applies because we never ask for order. That floor explains the model's speed ceiling being set by *constant factors only*: hash computation, one memory/network hop, serialization. Everything a relational engine adds (parsing, planning, constraint checks, secondary-index maintenance) is work per operation that KV declines to do.

The theoretical trade is **expressiveness**: with opaque values, the only queryable attribute is the key. Any richer question (range, predicate, join) requires either encoding the answer *into* keys (sort keys, index keys — precomputation) or scanning everything (O(n)). This is not an implementation gap; it is the contract. Ordered KV variants (DynamoDB sort keys within a partition; FoundationDB's globally ordered keyspace; the B-tree/LSM engines underneath) buy range queries for O(log n + k) by maintaining order — a strictly heavier structure than a hash table, which is why "hash-shard across nodes, order within a partition" is the standard composite design.

## 2. Consistent hashing, quantified

Problem: map keys to N nodes so that node changes move minimal data. `hash(k) mod N` remaps a fraction (N−1)/N ≈ **all keys** when N changes. Consistent hashing (Karger et al., 1997) hashes both keys and nodes onto a ring `[0, 2^m)`; a key belongs to the first node clockwise.

```text
Claim: adding one node to N moves only ~K/(N+1) of K keys (only the arc it captures).
Proof sketch: the new node lands between two existing nodes and takes over exactly
the sub-arc between its predecessor and itself; every other arc is untouched. ∎

But raw consistent hashing has high variance — with N random node positions, arc
lengths are exponentially distributed:
  E[arc] = 1/N, but P(some arc > c·lnN/N) is non-trivial; the largest arc is
  Θ(log N / N) w.h.p. — a node can own ~log N times its fair share.

Fix: VIRTUAL NODES — each physical node gets v points on the ring. Its total share
is a sum of v independent arcs; by concentration (law of large numbers), relative
load imbalance shrinks like O(1/√v). Typical v = 100–256 → imbalance a few %.
Bonus: heterogeneous hardware = proportional v; a departing node's load scatters
across MANY successors instead of dumping onto one neighbor.
```

Alternatives with the same goal, different constants: **Rendezvous/HRW hashing** (pick argmax of hash(k, node) — perfectly uniform, O(N) per lookup or tree-structured), and **fixed slot maps** (Redis Cluster's 16,384 slots: consistent hashing's benefits with an explicit, operator-visible slot→node table; rebalancing = moving slot ranges deliberately rather than emergent arcs).

> 🎞️ **See it animated:** [Consistent hashing](https://www.toptal.com/big-data/consistent-hashing)

## 3. Quorum replication: the R + W > N result

Replicate each key to **N** nodes (the next N distinct nodes clockwise — Dynamo's "preference list"). A write is acknowledged after **W** replicas confirm; a read consults **R** replicas and returns the newest version seen.

```text
Theorem (read-your-write intersection): if R + W > N, every read quorum
intersects every write quorum in ≥ 1 replica.
Proof: |R∩W| = R + W − |R∪W| ≥ R + W − N ≥ 1. ∎
→ some replica in any read set holds the latest acknowledged write; version
  metadata identifies it; the read returns it.

Tuning within N = 3:
  W=3, R=1 : fast reads, slow fragile writes (any dead node blocks writes)
  W=1, R=3 : fast writes, slow reads — and W=1 risks losing the sole copy
  W=2, R=2 : the balanced default — tolerates 1 dead node on both paths
  R+W ≤ N  : quorums may miss each other → stale reads possible (eventual)
Availability: writes tolerate N−W failures, reads tolerate N−R failures.
```

Dynamo-style systems add **sloppy quorums**: during failures, writes go to the next *healthy* nodes beyond the preference list (with a **hinted handoff** note: "this belongs to node A — deliver when it recovers"). This preserves write availability during partitions but **voids the intersection theorem** — the W acks may come from nodes outside any future read quorum, so R+W>N no longer guarantees fresh reads. Sloppy quorum is an availability device, not a consistency one. Background repair completes the picture: **read repair** (fix stale replicas noticed during reads) and **anti-entropy** with **Merkle trees** (compare replicas' hash trees; sync only differing subtrees — O(log n) comparison instead of full scans).

## 4. Why quorum intersection is not linearizability

**Linearizability** (Herlihy & Wing, 1990): every operation appears to take effect atomically at some instant between its invocation and response; reads after that instant see it. The subtle professional-level fact: **R+W>N alone does not give linearizability.**

```text
Counterexample (N=3, W=2, R=2): a write of x=1 is IN FLIGHT — replica A has it,
B and C don't yet.
  Reader 1 reads {A,B} → sees x=1 (newest version wins)
  Reader 2 reads {B,C} → sees x=0        ← later in real time, yet older value!
Real-time order violated while the write is partially applied. Fixes cost extra
round trips: read-repair BEFORE returning (the reader writes the newest value
back to a write quorum first), or CAS-style write rounds (ABD algorithm).
```

This is why systems that *must* be linearizable (etcd, ZooKeeper, DynamoDB's strongly-consistent reads against its Paxos-replicated partitions) route operations through **consensus** — a single serialization point per key range (Raft leader) — rather than overlapping quorums with client-side resolution. Raft gives linearizable writes by construction (log order); linearizable *reads* still require care (leader lease or ReadIndex round) because a deposed leader may serve stale data. Full treatment: [Concurrency & Coordination](../../18-concurrency-coordination/) and [Replication](../11-replication/).

> 🎞️ **See it animated:** [Raft consensus](https://thesecretlivesofdata.com/raft/) · [raft.github.io](https://raft.github.io/)

## 5. Conflict resolution: LWW, vector clocks, CRDTs

Accepting writes on multiple replicas during partitions (AP stance) means **concurrent versions** will exist. The resolution toolkit, in increasing sophistication:

**Last-writer-wins (LWW):** attach a timestamp; highest wins. Simple, and **provably lossy**: of two causally concurrent writes, one is silently discarded — with clock skew, possibly the one users consider newer. Acceptable for caches and idempotent state; unacceptable for carts (Dynamo's motivating example: LWW eats items).

**Vector clocks / version vectors:** each replica i keeps a counter; a version carries vector V. `V1 < V2` (≤ everywhere, < somewhere) means V1 is an ancestor — discard it safely. Incomparable vectors = **genuinely concurrent** — keep both *siblings* and surface them to resolution logic (Dynamo returned both carts; the app unioned items). The formal property: vector clocks characterize causality exactly — `V1 < V2 ⟺ write1 happened-before write2`. Cost: vector growth with actor count, and the app must own merge logic.

**CRDTs (conflict-free replicated data types):** design the state so merge is automatic — a join-semilattice where merge is commutative, associative, idempotent (e.g., G-counter: per-replica counters, merge = elementwise max, value = sum; OR-Set for add/remove with unique tags). **Theorem:** replicas applying the same set of updates in any order converge (strong eventual consistency). Redis Enterprise CRDBs and Riak DTs productionize this. The catch: the invariants you can express are limited — a CRDT can't enforce "balance ≥ 0" (that's a global invariant needing coordination — back to consensus).

## 6. The consistency spectrum, staged

The same `put(x, 1)` under the three regimes — what the client is promised at each stage:

```mermaid
sequenceDiagram
    autonumber
    participant Cl as Client
    participant L as Leader / Coordinator
    participant R1 as Replica B
    participant R2 as Replica C
    Note over Cl,R2: ① LINEARIZABLE (etcd/Raft): ack ⇒ committed on majority, totally ordered
    Cl->>L: put(x,1)
    L->>R1: AppendEntries(x=1)
    L->>R2: AppendEntries(x=1)
    R1-->>L: ok (majority with leader)
    L-->>Cl: ACK — every subsequent read (via ReadIndex) sees x=1
    Note over Cl,R2: ② QUORUM AP (Dynamo, W=2): ack ⇒ on W nodes; siblings possible
    Cl->>L: put(x,1)  [coordinator]
    L->>R1: write
    par
      R1-->>L: ok
    and
      L->>R2: write (may lag / fail → hinted handoff)
    end
    L-->>Cl: ACK — reads with R+W>N see it, unless sloppy quorum was used
    Note over Cl,R2: ③ ASYNC CACHE (Redis primary→replica): ack ⇒ on ONE node
    Cl->>L: SET x 1
    L-->>Cl: ACK immediately
    L--)R1: replicate (async, best-effort)
    Note over R1: failover now ⇒ x=1 never happened
```

Reading the diagram as engineering economics: each step down removes coordination from the write path — ① pays a majority round trip (~1 RTT to the slowest majority member, cross-AZ ~1–2 ms, cross-region ~50–150 ms), ② pays W parallel replica writes, ③ pays nothing and promises nothing. Latency, availability, and consistency are the same budget spent three ways. This is PACELC made mechanical.

## 7. Redis's single-threaded model, analyzed

Redis executes commands on **one event-loop thread** (I/O threads since 6.0 only parse/write sockets). This is a scheduling-theory choice, not a limitation to apologize for:

- **Atomicity for free:** commands serialize by construction — no locks, no latches, no lock-manager overhead. §3 of [middle.md](middle.md)'s entire atomicity toolkit rests on this.
- **The M/M/1 view:** one server, arrival rate λ, service rate μ (~10⁵+ simple ops/s). Mean latency W = 1/(μ−λ) — the hockey stick applies to the *single* thread: at λ = 0.9μ, waiting time is 9× service time. And because there is exactly one server, **a single slow command is a head-of-line block**: one `KEYS *` taking 500 ms delays *every* queued command by up to 500 ms. Hence the operational commandments: no O(N) commands on large collections, `SLOWLOG` alerts, Lua kept tiny. Formally: P99 latency ≥ P(slow command in queue ahead) × its duration — heavy tails in service time translate directly into heavy tails in everyone's latency.
- **Throughput scaling** is therefore *horizontal by keyspace* (Cluster slots, §2), never by adding threads to one keyspace — which preserves per-key serialization (the consistency model) while multiplying μ.

Contrast Memcached (multithreaded, mutex-per-slab): higher single-node throughput on flat GET/SET, no data structures, no atomic multi-step server-side ops — the two designs occupy different points on the same trade curve.

## 8. PACELC classification of real KV systems

| System | Partition | Else | Mechanism behind the letters |
|---|---|---|---|
| Dynamo-style (Riak, Cassandra-as-KV, Voldemort) | **PA** | **EL** | Sloppy quorums + hinted handoff keep writes available; R/W tunable per op |
| DynamoDB (default reads) | PA | EL | Eventually consistent reads from any replica |
| DynamoDB (strong reads / transactions) | **PC** | **EC** | Reads routed through the partition's replicated log (leader) |
| Redis (async replica, Sentinel) | PA* | EL | *Availability via failover that may discard acked writes — weaker than quorum PA |
| Redis WAIT / MemoryDB | toward PC | EC | Synchronous replication to majority/log before ack |
| etcd / ZooKeeper / Consul | **PC** | **EC** | Raft/ZAB: minority partitions refuse service; linearizable ops |

The professional reading of this table: the column isn't a brand attribute — it's **per-operation** in well-designed systems (DynamoDB appears twice; Cassandra's `ONE` vs `QUORUM` vs `ALL` moves it around the grid per query). The engineering question is never "is this store CP or AP" but "which operations in my workload buy consistency, and which buy latency" — the tunable-consistency discipline covered in [consistency models](../../19-building-blocks/) and applied per-keyspace in [senior.md](senior.md)'s two contracts.

---

*Next step:* [Key-Value Stores — Staff](staff.md)
