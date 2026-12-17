# Relational Databases (RDBMS) — Senior

At senior level you **own** the relational database end-to-end: its availability target, its failure modes, its growth path, and the runbooks your team executes at 3 a.m. This page covers what ownership means in practice — HA topology, backup/recovery discipline, zero-downtime schema changes, capacity planning, and making the engine/hosting choice with quantified trade-offs.

## Table of Contents

1. [What you own](#1-what-you-own)
2. [Defining the SLOs](#2-defining-the-slos)
3. [High availability: primary failover](#3-high-availability-primary-failover)
4. [Backups are for restores](#4-backups-are-for-restores)
5. [Zero-downtime schema migrations](#5-zero-downtime-schema-migrations)
6. [Capacity planning and headroom](#6-capacity-planning-and-headroom)
7. [Choosing engine and hosting](#7-choosing-engine-and-hosting)
8. [The runbook: top failure scenarios](#8-the-runbook-top-failure-scenarios)
9. [Senior checklist](#9-senior-checklist)

---

## 1. What you own

The database is the component with **state**, which makes it the component where mistakes are irreversible. A senior engineer owns:

- **Availability** — the failover story, tested, with a measured RTO.
- **Durability** — backups that restore, with a measured RPO.
- **Performance** — latency SLOs per query class, capacity headroom, a plan for the next 10×.
- **Change safety** — schema migrations that cannot lock up production.
- **The paper trail** — ADRs for engine/hosting choices, runbooks for failures.

Everything below is one of these five, made concrete.

## 2. Defining the SLOs

"The database should be fast and up" is not ownable. Write it down:

```text
Availability : 99.95% monthly for the write path (≤ 21.9 min downtime/month)
Read latency : P99 ≤ 10 ms for point reads, P99 ≤ 100 ms for listing queries
Write latency: P99 ≤ 25 ms for single-row transactional writes
Durability   : RPO ≤ 5 min (max data loss), RTO ≤ 10 min (max time to restore service)
Replica lag  : P99 ≤ 2 s; reads routed away above 5 s
```

Two subtleties that separate senior from middle:

- **Separate read and write availability.** With replicas, reads can survive a primary failure; writes cannot until failover completes. Your write-path SLO is bounded by failover time.
- **RPO/RTO are decided by business, implemented by you.** RPO ≤ 5 min dictates continuous WAL archiving (not nightly dumps). RTO ≤ 10 min dictates automated failover (not paging a human to run scripts). Costs scale steeply as these numbers shrink — surface the trade-off to stakeholders rather than silently absorbing it.

## 3. High availability: primary failover

A single primary is a SPOF. The standard topology: primary + replicas + an **automated failover orchestrator** (Patroni for PostgreSQL, Orchestrator/InnoDB Cluster for MySQL, or your cloud's managed HA).

```mermaid
stateDiagram-v2
    [*] --> Healthy: primary serving writes
    Healthy --> Suspected: health checks fail (e.g. 3 × 5 s)
    Suspected --> Healthy: transient blip, checks recover
    Suspected --> Failover: orchestrator confirms via quorum
    Failover --> Promoting: pick most-caught-up replica,\nfence old primary (STONITH)
    Promoting --> Catchup: promote replica to primary,\nrepoint app connections (DNS/VIP/proxy)
    Catchup --> Healthy: new replica cloned,\ntopology restored
```

The three failure-design questions you must be able to answer:

1. **Split brain** — what prevents the *old* primary from accepting writes after failover? (Fencing/STONITH, or a proxy layer that only routes to the orchestrator-blessed primary.) Two primaries accepting writes is the worst incident a relational system can have: divergent data with no automatic merge.
2. **Data loss on promotion** — with async replication, the most-caught-up replica may still be behind. Failover trades RPO for RTO. If zero loss is required, you need synchronous replication (`synchronous_commit = on` with a sync standby) and you pay for it on every commit's latency.
3. **Client behavior during the gap** — writes fail for 10–60 s during promotion. Do apps retry idempotently? Queue? Error out? Decide *before* the incident.

Deep dive: [Database HA & Failover](../22-database-ha-and-failover/) and [Replication](../11-replication/).

## 4. Backups are for restores

Nobody needs backups; everybody needs **restores**. The senior standard:

- **Full snapshots + continuous WAL/binlog archiving** → point-in-time recovery (PITR) to any second. This is what saves you from the failure replication can't fix: `DELETE FROM users` *replicates perfectly* to every replica. Only PITR rewinds it.
- **Restore drills on a schedule.** A backup that has never been restored is a hope, not a backup. Quarterly at minimum: restore to a scratch environment, measure the wall-clock time, verify with checksums/row counts. That measured time *is* your real RTO for data-corruption incidents.
- **Off-site + separate credentials.** Backups must survive both region failure and a compromised production account.

| Scenario | What saves you | What does NOT |
|---|---|---|
| Primary hardware death | Replica failover | Backups (too slow) |
| Bad `DELETE`/`UPDATE`, app bug writing garbage | PITR to just before the mistake | Replicas (replicated the mistake) |
| Region outage | Cross-region replica or restored backup | Same-region anything |
| Compromised prod credentials | Off-site backups, separate account | Anything reachable with prod creds |

Full treatment: [Backup, Restore & PITR](../23-backup-restore-and-pitr/).

## 5. Zero-downtime schema migrations

DDL takes locks. On a big, busy table, a careless `ALTER TABLE` queues every query behind it — a self-inflicted outage. Senior rules:

- **Know your engine's lock behavior per operation.** In modern PostgreSQL, `ADD COLUMN` (even with a constant default) is instant; `ADD COLUMN ... NOT NULL` without a default, type changes, and most constraint additions rewrite or scan the table. MySQL 8 has `ALGORITHM=INSTANT` for a subset of changes; for the rest use gh-ost or pt-online-schema-change (shadow-table copy + trigger/binlog catch-up + atomic swap).
- **`lock_timeout` on every migration.** Even a fast DDL can queue behind one long-running query, and then *everything* queues behind the DDL. `SET lock_timeout = '2s'` makes the migration fail fast instead of stalling production; retry off-peak.
- **Expand → migrate → contract** for anything incompatible (renames, type changes, moving data):

```text
Phase 1 EXPAND   : add new column/table alongside the old (backward compatible)
Phase 2 MIGRATE  : dual-write from app; backfill old rows in small batches (sleep
                   between batches, watch replica lag); verify counts/checksums
Phase 3 CONTRACT : switch reads to new; stop dual-writes; drop old — days later,
                   after bake time, as its own reversible deploy
```

- **Create indexes concurrently** (`CREATE INDEX CONCURRENTLY` in PostgreSQL) — slower to build, no write-blocking.
- Every migration ships with a **rollback plan** — and "restore from backup" is not a rollback plan for a bad migration; expand/contract *is*.

## 6. Capacity planning and headroom

You must know, with numbers, where the database is on its capacity curve — because queueing theory (see [professional.md](professional.md)) guarantees latency explodes as utilization approaches 1, and because the fixes (sharding, major upgrades) take quarters, not days.

```text
Watch (per class: point reads / list reads / writes):
  QPS and P99 latency          — trend over months, not days
  CPU %, buffer-pool hit ratio — cache hit < 99% on OLTP → RAM pressure
  Disk: IOPS vs provisioned, storage growth %/month, time-to-full
  Connections vs max; replica lag P99; lock waits & deadlocks/min

Rules of thumb:
  Sustained CPU > 60–70%      → start the next scaling step NOW (it takes months)
  Working set no longer fits buffer pool → latency cliff is near
  Single-primary write ceiling reached   → vertical bump buys time; sharding
                                           ([12.12](../12-sharding-and-partitioning/)) or
                                           distributed SQL ([12.10](../10-newsql-distributed-sql/))
                                           is the real answer — start the design early
```

The scaling ladder, in order of increasing pain: query/index tuning → more RAM (buffer pool) → read replicas + caching → vertical primary upgrade → partitioning large tables → sharding / distributed SQL. Each rung buys time to prepare the next; the senior mistake is discovering rung N is exhausted while rung N+1 needs six months.

## 7. Choosing engine and hosting

The engine question (PostgreSQL vs MySQL) is usually settled by team expertise and ecosystem — both are fine. The consequential decision is **hosting**:

| Option | Wins when | Hidden cost |
|---|---|---|
| Self-managed (VMs/K8s) | Cost-sensitive at scale; need extensions/superuser; data-residency constraints | You build HA, backups, patching, upgrades — and staff on-call for them |
| Managed (RDS, Cloud SQL) | Default for most teams: HA/backup/patching are checkboxes | ~1.5–2× infra cost; no superuser; forced maintenance windows; extension allowlist |
| Cloud-native (Aurora, AlloyDB) | Need fast replica scaling, storage autoscaling, faster failover | Premium price; deeper lock-in; subtle behavior differences from vanilla engine |

Decide with a one-page ADR: TCO at 1×/10× scale (infra + people-hours + on-call), the exit path from each option, and which SLO each can actually meet. Managed is the right default; self-managed is justified by scale economics or hard requirements, not pride.

## 8. The runbook: top failure scenarios

Write these down before they happen; game-day the top three yearly:

1. **Primary down** → verify orchestrator failed over; confirm old primary fenced; check app error rates; clone replacement replica.
2. **Replica lag spiking** → find the cause (long transaction on replica? vacuum? bulk write on primary?); route reads to primary if lag > threshold; throttle the bulk job.
3. **Connections exhausted** → identify the leaking/spiking client via `pg_stat_activity`; kill idle-in-transaction sessions; verify pooler config; raise limits only with RAM headroom.
4. **Disk near full** → confirm what's growing (WAL not archiving? bloat? genuine data growth); extend volume; fix archiving; schedule bloat cleanup.
5. **Bad deploy wrote garbage** → stop writes to affected tables; determine blast window from logs; PITR clone; reconcile.
6. **Lock pileup** → find the head blocker (`pg_locks`/`pg_blocking_pids()`), terminate it, ensure the app change that caused it is reverted.

Each entry: detection signal (the alert), diagnosis queries (copy-pasteable), remediation steps, escalation path, and the post-incident action list.

## 9. Senior checklist

- [ ] SLOs written: availability (read/write separately), latency per query class, RPO, RTO.
- [ ] Automated failover deployed with fencing; failover tested in a game day, RTO measured.
- [ ] PITR-capable backups, off-site, restore-drilled quarterly with measured restore time.
- [ ] Migration policy enforced in CI: `lock_timeout`, concurrent index builds, expand/migrate/contract for incompatible changes.
- [ ] Capacity dashboard with 6-month trends; next scaling rung identified and designed before it's needed.
- [ ] Hosting/engine decision captured as an ADR with TCO and exit path.
- [ ] Runbooks exist for the six scenarios above; top three exercised in the last year.

*Next step:* [Relational Databases — Professional](professional.md)
