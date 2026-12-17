# Relational Databases (RDBMS) — Interview Questions

Questions grouped by level, with strong answers. In system-design interviews the relational database is rarely the headline topic — it's the default component whose *limits* you're expected to know precisely: when it holds, when it breaks, what replaces it and at what cost.

## Table of Contents

1. [Junior questions](#1-junior-questions)
2. [Middle questions](#2-middle-questions)
3. [Senior questions](#3-senior-questions)
4. [Professional / deep-dive questions](#4-professional--deep-dive-questions)
5. [Staff-level discussion prompts](#5-staff-level-discussion-prompts)
6. [Red flags interviewers watch for](#6-red-flags-interviewers-watch-for)

---

## 1. Junior questions

**Q1: What is a relational database, and what problem do foreign keys solve?**
> Data lives in typed tables; rows are identified by primary keys; foreign keys reference rows in other tables and the engine *enforces* the reference — you can't create an order for a nonexistent customer. This kills duplication (store a fact once, reference it everywhere) and makes invalid states unrepresentable.

**Q2: Explain ACID with a concrete example.**
> Money transfer: debit Alice, credit Bob. **Atomicity** — both or neither, even on crash mid-way. **Consistency** — constraints hold before and after (no negative balances if a CHECK forbids them). **Isolation** — concurrent transfers don't see each other's half-done state. **Durability** — once COMMIT returns, the transfer survives power loss (it's in the write-ahead log on disk).

**Q3: Why not just use one big table?**
> Duplication: each order row carrying the customer's name/address means updates must find every copy — miss one and data disagrees with itself (update anomaly). Normalization stores each fact once; JOINs recombine facts at query time.

**Q4: Where does the relational database sit in a typical web architecture?**
> Behind stateless app servers, as the **system of record**. App tier scales by adding instances; caches (Redis) hold disposable copies for speed; the RDBMS holds truth and gets the durability/HA investment.

## 2. Middle questions

**Q5: An endpoint is slow. Walk me through diagnosing a database cause.**
> Slow-query log or APM to find the query → `EXPLAIN ANALYZE`. Look for sequential scans on large tables, huge "rows removed by filter," estimated-vs-actual row mismatches. Fix is usually a composite index matching the WHERE/ORDER BY shape — respecting the leftmost-prefix rule — or a query rewrite. Also check for N+1: 50 fast queries beat none of the plans; the fix is eager loading, not indexing.

**Q6: What is the N+1 problem?**
> Fetch N parent rows, then loop issuing one child query per row: N+1 round trips. Latency scales with page size even though each query is fast. Fix: JOIN or batched `IN` query / ORM eager loading.

**Q7: Two concurrent requests decrement the same inventory count; sometimes a decrement is lost. Why, and what are the fixes?**
> Read-modify-write race (lost update): both read 10, both write 9. Fixes: (1) atomic `UPDATE stock = stock - 1 WHERE id = ? AND stock > 0`; (2) pessimistic `SELECT ... FOR UPDATE`; (3) optimistic version column with retry. Prefer (1) when the mutation is expressible in SQL.

**Q8: Your app reads its own write and doesn't see it. What happened?**
> Write went to the primary; the subsequent read hit an async replica that hadn't applied it yet (replication lag). Fixes: read-your-writes routing (pin the user to primary briefly or until the replica passes the write's log position), or pin consistency-critical reads to the primary permanently.

**Q9: Why do databases limit connections, and what's the standard fix?**
> Each connection is a process/thread plus memory; thousands of them thrash the server before query capacity is reached. App-side pools reuse connections; a middle-tier pooler (PgBouncer/ProxySQL) multiplexes thousands of client connections onto tens of server connections.

## 3. Senior questions

**Q10: Design the HA story for a payments database. What are the hard parts?**
> Primary + replicas + automated failover (e.g., Patroni). Hard parts: (1) **split brain** — fence the old primary (STONITH / proxy-enforced routing) so two nodes never accept writes; (2) **RPO on promotion** — async replication can lose the last transactions on failover, so payments justify a synchronous standby at the cost of commit latency; (3) **client behavior** during the 10–60 s write gap — idempotent retries with keys, so a timed-out transfer isn't double-applied.

**Q11: How do you change a column type on a 2 TB table without downtime?**
> Expand/migrate/contract. Add the new column; dual-write in the app; backfill in batches (with `lock_timeout`, sleeping between batches, watching replica lag); verify counts/checksums; switch reads; stop dual-writes; drop the old column days later as its own deploy. Never a single in-place `ALTER` — it rewrites the table under an exclusive lock.

**Q12: Replication exists — why do you still need backups?**
> Replicas replicate mistakes perfectly: a bad `DELETE` or corrupting deploy propagates in milliseconds. Only point-in-time recovery (base backup + WAL archive) can rewind to just-before-the-mistake. Backups also cover region loss and compromised prod credentials (off-site, separate account). And an untested restore isn't a backup — drill it, measure the restore time; that time is your real RTO.

**Q13: When would you shard, and what does it cost you?**
> Only after cheaper rungs are spent: tuning, RAM, replicas+caching, vertical scaling, partitioning+archival. Sharding costs: cross-shard queries and transactions (fan-out, no global ACID without heavy machinery), resharding operations, hot-shard risk from skewed keys, and permanent app complexity (every query needs the shard key). Often the honest alternatives are "buy a bigger primary" or "move to distributed SQL and pay in latency."

## 4. Professional / deep-dive questions

**Q14: How does MVCC let readers avoid blocking writers? What's the garbage-collection consequence?**
> Writers create new row versions instead of overwriting (PostgreSQL: xmin/xmax transaction-id stamps); each transaction reads the versions visible to its snapshot. No read locks → readers and writers never block each other; only write-write conflicts block. Consequence: dead versions accumulate and must be vacuumed; a long-lived snapshot (idle-in-transaction session) pins every version created since it started → bloat, and in PostgreSQL, transaction-id wraparound pressure.

**Q15: PostgreSQL REPEATABLE READ is snapshot isolation. What anomaly survives, and how do you kill it?**
> **Write skew**: two transactions read overlapping data, write disjoint rows, each invalidating the other's premise — e.g., both check "≥2 doctors on call" then each removes a different doctor; both commit; invariant broken. No write-write conflict, so SI allows it. Fixes: SERIALIZABLE (SSI detects the antidependency cycle and aborts one), or materialize the conflict — `FOR UPDATE` a token row, or express the invariant as a constraint the engine checks.

**Q16: What exactly does the write-ahead log guarantee, and how does crash recovery use it?**
> Rule: log records reach disk before the data pages they describe; COMMIT waits only for the log fsync (sequential I/O). Recovery (ARIES pattern): analysis (find active txns/dirty pages from checkpoint), redo (repeat history to exact pre-crash state, including uncommitted work), undo (roll back uncommitted transactions, logging the undo so recovery itself is restartable). Net guarantee: committed = durable, uncommitted = gone. Same log stream powers replication and PITR.

**Q17: Why does a point read on a billion-row table cost ~1 disk I/O?**
> B-tree height is log_fanout(N); with fanout ~250, a billion keys is 4 levels. Root and inner levels live in the buffer pool; only the leaf may need disk. Cost grows logarithmically — dataset size alone doesn't degrade indexed reads; working set vs RAM does.

**Q18: Give a principled reason optimizer plans go wrong on multi-predicate queries.**
> Selectivity estimates assume predicate independence: sel(a AND b) = sel(a)·sel(b). Correlated predicates (city='Zurich' AND country='CH') make the estimate orders of magnitude low; errors compound multiplicatively across joins; a nested-loop chosen for "3 rows" that's actually 3 million melts. Fixes: extended statistics on correlated columns, rewrites, fewer joins in hot paths. Diagnostic: estimated-vs-actual rows per plan node.

## 5. Staff-level discussion prompts

**Q19: A team proposes Cassandra for a new service currently doing ~500 writes/s. How do you respond?**
> Ask for workload numbers and the 10× trajectory first. 500 w/s with relational access patterns is one PostgreSQL primary with headroom for years. Adopting wide-column costs: no ad-hoc queries/joins, eventual-consistency reasoning in app code, and — the org cost — a second database platform to staff, secure, back up, and train for. If their real concern is future scale, the answer is a written exit path from PostgreSQL, not paying the distributed tax on day one. Paved road with an exception process, not decree.

**Q20: When is self-hosting PostgreSQL justified over RDS?**
> Do the math, not the vibes: managed premium (~50–100% over compute) across the fleet vs a real platform team (2–4 engineers, fully loaded, plus opportunity cost) that you must hire and retain for years. Below ~$1M/yr managed spend, self-hosting to save money is a mistake; it becomes defensible with big steady fleets, hard requirements (extensions, superuser, residency), or at spend levels where the premium funds the team several times over. Also price the risk difference: RDS's failover/backup engineering is amortized across a million customers; yours isn't.

**Q21: Two product teams want write access to the orders database. What do you do?**
> Refuse the shared-writes pattern and offer alternatives: the owning team exposes an API or publishes events/CDC. Integration-via-database couples release cycles, freezes the schema (any change breaks unknown consumers), and turns the DB into the org's hidden coupling point per Conway's law. Enforce with per-service credentials, not policy docs. If the second team's need is truly transactional-with-orders, that's a signal the service boundary is wrong — fix the boundary, don't share the database.

## 6. Red flags interviewers watch for

| Red flag | What it signals |
|---|---|
| "We'll use NoSQL because it scales" (no numbers) | Cargo-culting; can't size a workload |
| Sharding proposed before replicas/caching/vertical are exhausted | Doesn't know the scaling ladder or its costs |
| "Backups = replication" | Has never handled a bad-deploy data incident |
| No answer for replication lag in a read-replica design | Hasn't run one in production |
| Schema change = "just run ALTER" on a huge hot table | Missing operational scar tissue |
| Can't name what SERIALIZABLE buys over snapshot isolation (at senior+) | Theory gap that bites in financial/inventory domains |

*Next step:* back to the topic root — continue with [Key-Value Stores](../02-key-value/junior.md).
