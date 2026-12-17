# Relational Databases (RDBMS) — Staff / Principal Level

> **Axis:** organizational scope & judgment — not deeper theory (that is [professional.md](professional.md)).
> The question here: how do you wield relational databases across many teams, over years, under real cost and political constraints — and when do you stop people from using them?

## Table of Contents

1. [The decision that outlives everyone](#1-the-decision-that-outlives-everyone)
2. [Paved road: standardize the default](#2-paved-road-standardize-the-default)
3. [Build vs buy vs adopt at portfolio scale](#3-build-vs-buy-vs-adopt-at-portfolio-scale)
4. [Cost and unit economics](#4-cost-and-unit-economics)
5. [The shared-database trap and ownership boundaries](#5-the-shared-database-trap-and-ownership-boundaries)
6. [Evolution: the 10× question and exit paths](#6-evolution-the-10×-question-and-exit-paths)
7. [When NOT to use a relational database](#7-when-not-to-use-a-relational-database)
8. [Second-order consequences](#8-second-order-consequences)
9. [Staff checklist](#9-staff-checklist)

---

## 1. The decision that outlives everyone

A database choice is among the longest-lived decisions in a company. App frameworks get rewritten; the orders database from 2015 is still there, because **data has gravity**: everything integrates with it, every migration must move it without losing a row, and the risk of touching it grows with its value. Staff-level framing: you are not choosing a database for this project — you are choosing what fifty engineers who haven't been hired yet will be operating in 2032. That asymmetry justifies decision-making rigor (ADRs, exit-path analysis) that would be overkill for reversible choices.

Relational engines have a specific superpower in this frame: they are the **most reversible** mainstream choice. SQL skills are universal, migration tooling is mature, and every vendor and cloud offers a compatible target. Part of the staff case for "PostgreSQL by default" is not that it's optimal everywhere — it's that it's *rarely a one-way door*.

## 2. Paved road: standardize the default

At org scale, the expensive thing is not any single database — it's **variance**. Five teams running PostgreSQL, MySQL, MongoDB, DynamoDB, and CockroachDB means five backup regimes, five failover playbooks, five sets of on-call expertise, five security-review targets.

The staff move is a **paved road**: one blessed relational offering (e.g., "managed PostgreSQL, these instance tiers, HA and PITR preconfigured, provisioned via this Terraform module") that is dramatically easier to adopt than anything else. Teams *may* deviate — through a lightweight exception process that requires writing down why. You get standardization by making the default excellent, not by decree.

```mermaid
flowchart TD
    A[Team needs a datastore] --> B{Paved road fits?<br/>relational, ≤ few TB,<br/>standard SLOs}
    B -- yes, ~85% of cases --> C[Blessed managed PostgreSQL<br/>Terraform module: HA + PITR + monitoring included]
    B -- no --> D[Exception ADR:<br/>workload numbers, why the default fails,<br/>ops plan, exit path]
    D --> E{Architecture review}
    E -- approved --> F[Specialized store<br/>owning team staffs its on-call]
    E -- gap is fixable --> C
    C & F --> G[Registered in the data catalog:<br/>owner, tier, PII class, backup policy]
```

What the platform team owns vs what product teams own must be explicit: platform owns the engine's availability, backups, patching, and version lifecycle; product teams own their schema, query performance, and data quality. Ambiguity here is where 3 a.m. pages go unanswered.

## 3. Build vs buy vs adopt at portfolio scale

| Option | When it wins | Hidden cost |
|---|---|---|
| Managed cloud (RDS/Cloud SQL) | Default. Team-hours are the scarcest resource | 1.5–2× infra premium; ceiling on control (extensions, superuser, kernel tuning) |
| Cloud-native (Aurora/AlloyDB) | Replica elasticity, storage autoscaling genuinely needed | Deepest lock-in in the relational space; exit = full migration project |
| Self-managed OSS | Big steady-state fleet (premium × fleet > cost of a 2–4 person DB platform team); hard residency/compliance needs | You are now a database company on the side: patching, HA engineering, 24/7 on-call, hiring |
| Commercial (Oracle/SQL Server) | Legacy estate; a specific feature/vendor mandate | License cost scales with success; audits; negotiating position decays over time |

The break-even worth computing rather than intuiting: managed premium ≈ 50–100% over raw compute. A fleet spending $2M/yr on managed relational is paying roughly $0.7–1M/yr for operations-as-a-service — that only beats self-hosting if a competent 3-person platform team (~$900k+ fully loaded) *plus* their opportunity cost exceeds it. Below ~$1M/yr managed spend, self-hosting to save money is almost always a mistake dressed as engineering pride. Above ~$5M/yr, the CFO will find the question for you — have the analysis ready before they do.

## 4. Cost and unit economics

Staff engineers translate database spend into **unit economics**: cost per order, per active user, per tenant. That conversion is what makes trade-offs legible to the business.

- **The big levers, in typical order of yield:** right-sizing over-provisioned instances (the fleet-wide audit nobody has done in 3 years), storage tiering (that 6 TB of cold audit rows in the OLTP database costs premium IOPS-class storage — archive to object storage), replica count honesty (is the third replica load-bearing or a 2019 incident's scar tissue?), reserved-instance/committed-use coverage, and — the quiet killer — **cross-AZ/egress traffic** from chatty replication topologies.
- **OLTP is not the analytics substrate.** The recurring org failure: analysts hammer the production replica, the DB grows read replicas to serve BI, cost balloons, and OLTP latency becomes hostage to dashboard queries. The fix is architectural (CDC into an OLAP store — [12.18](../18-oltp-vs-olap/), [12.5](../05-column-oriented-olap/)) and it's a staff-level negotiation because it crosses org boundaries between product engineering and data teams.
- Watch the **cost-per-unit trend, not the bill**. A bill growing 40% while orders grow 60% is healthy; flat spend with flat growth may hide a database one Black Friday from its ceiling.

## 5. The shared-database trap and ownership boundaries

The most consequential relational anti-pattern at org scale is not technical — it's **N teams writing to one database**. Integration-via-database couples every team's release to every other's schema; nobody can change a column without a cross-org negotiation; the schema fossilizes; eventually someone proposes The Great Rewrite.

Staff position: **a database belongs to exactly one service/team**. Others get data via APIs or events, never via `SELECT` into your tables. Conway's law is the mechanism ([§37](../../37-sociotechnical-org-design/)): the coupling you allow in the database becomes the org chart's coupling. Enforce with credentials (per-service DB users with no cross-schema grants), not with documentation.

The corollary decision — **when one team's monolithic database should split** — is a migration measured in years ([§36](../../36-large-scale-migrations/)). The staff judgment is sequencing: split along the seams where team boundaries already exist, extract read paths first (CDC/read replicas per bounded context), move writes last, and resist splitting stores whose transactions genuinely need to be atomic together — a distributed transaction across two databases is strictly worse than one well-indexed monolith table.

## 6. Evolution: the 10× question and exit paths

For every relational system of record, keep a live answer to: **where does this break at 10× current load, and what's the path out?**

```text
Growth pressure          → Path (in order of preference)
Read volume              → caching + replicas (weeks; cheap; done many times)
Data volume (cold-heavy) → partitioning + archival tiering (months)
Write volume / dataset   → 1) vertical headroom left? buy it (buys 1–2 years)
beyond one primary         2) app-level sharding — Vitess/Citus or hand-rolled
                              (12–24 months, org-wide change to query patterns)
                           3) distributed SQL — CockroachDB/Spanner
                              ([12.10](../10-newsql-distributed-sql/)) — new engine,
                              new failure modes, new on-call skills
Reversibility check      → am I one-way-dooring? Aurora-specific features,
                           engine-specific SQL in 40 services, PII spread across
                           400 tables with no lineage — each quietly welds exits shut
```

The staff discipline is starting the next rung **when the current one hits ~50% of its ceiling**, because rungs 2–3 take longer to build than the remaining headroom lasts. And the honest counterweight: most systems never see 10×. Designing for hypothetical scale has real, immediate cost — the judgment is knowing which systems carry a credible 10× trajectory (checkout, events pipeline) and which don't (the internal admin tool does not need Spanner).

## 7. When NOT to use a relational database

The default is strong precisely so that deviations are meaningful. Genuine reasons to leave the paved road:

- **The access pattern is a key lookup at extreme scale** — sessions, carts, feature flags at millions of QPS: key-value ([12.2](../02-key-value/)) wins on cost and latency.
- **Write volume or dataset size structurally exceeds one primary** and the model is naturally partition-local — wide-column ([12.4](../04-wide-column/)) or distributed SQL.
- **Analytics over billions of rows** — columnar OLAP ([12.5](../05-column-oriented-olap/)); see §4's trap.
- **Search, vectors, graphs, time-series at volume** — purpose-built stores ([12.8](../08-search-engine/), [12.9](../09-vector/), [12.6](../06-graph/), [12.7](../07-time-series/)).

And the reverse failure — over-engineering *past* relational — is more common in practice: choosing Cassandra "for scale" at 200 writes/second, adopting a document store because migrations feel annoying, microservices with a database-per-service before any service has load. A staff engineer's most valuable sentence is often: **"PostgreSQL on one primary with replicas will carry this product for five years; spend the innovation budget elsewhere."** (PostgreSQL's JSONB, full-text, and pgvector cover a remarkable share of "we need a specialized store" claims at moderate scale — demand the workload numbers first.)

## 8. Second-order consequences

Effects that surface 6–24 months after the decision, which the deciding meeting never discusses:

- **Hiring and on-call gravity.** Choose an exotic store and every future hire needs training on it; choose PostgreSQL and the labor market is your talent pool. On-call quality follows the same curve.
- **Schema calcification.** Year one, migrations are easy. Year four, the `orders` table has 90 columns, 14 consumers, and every rename is a quarter-long project. Counter-forces must be installed early: expand/contract discipline, schema linting in CI, data contracts on CDC streams ([§42](../../42-data-governance-contracts/)).
- **Compliance surface.** The relational system of record is where PII concentrates → GDPR deletion, residency, and audit obligations land here ([§28](../../28-data-privacy-compliance/)). Retrofitting deletion onto a 400-table schema with no PII inventory costs more than designing it in.
- **The metric to watch:** schema-migration lead time (idea → applied in prod) and count of cross-team blocking dependencies per quarter. Rising trends mean the database is becoming the org's coupling point — act before The Great Rewrite becomes the only politically viable option.

## 9. Staff checklist

- [ ] A paved-road relational offering exists (module + HA + PITR + monitoring); exceptions require an ADR with workload numbers and exit path.
- [ ] Every database has exactly one owning team; cross-team access is API/event-only, enforced by credentials.
- [ ] Managed-vs-self-hosted decision revisited with actual TCO math at each doubling of spend.
- [ ] Unit-economics dashboard: cost per order/user/tenant, trended; OLTP isolated from analytics via CDC.
- [ ] For each system of record: written 10× answer, current-ceiling utilization, and the trigger point for starting the next scaling rung.
- [ ] "When NOT relational" and "when NOT to leave relational" both documented, so neither cargo cult wins.
- [ ] Schema-migration lead time tracked as an org health metric.

*Next step:* this is the top tier — revisit [interview.md](interview.md) and apply at portfolio scale.
