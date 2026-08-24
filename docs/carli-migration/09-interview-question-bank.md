# 09 — Interview Question Bank

> Structured as **question → what is actually being tested → model answer**.
>
> The framing throughout follows your point: nobody asks *"what steps did you
> run?"* They ask *"what was the best approach, and why — knowing the
> trade-offs?"* So every answer below leads with the decision and the
> alternative rejected. An answer with no stated downside is an answer that
> hasn't been thought through, and that is exactly where a senior interviewer
> will push.
>
> **The strongest single asset you have is the D-1 defect.** A concrete race
> condition that survived four fix attempts over 13 months, which you found by
> reading the code, diagnosed precisely, and fixed with a one-line semantic
> change plus a lease. Almost any concurrency, testing, or
> "tell-me-about-a-hard-bug" question can be routed to it. Have it ready in a
> 90-second version and a 5-minute version.

### How to read this bank

Questions fall into three kinds, and it's worth knowing which you're answering:

| Kind | Sections | What it proves |
|---|---|---|
| **Project-specific** — only make sense for this system | A, B (most), K2, L | That you did the work and understood it |
| **Stack-specific** — the chosen technology's behaviour decides the answer | **N**, parts of D, E, G | That you've *run* this stack, not just chosen it |
| **Fundamentals** — asked in any Spring/Postgres role | C, F, H, I, J | Baseline competence |

Every fundamentals answer here is **anchored to a real decision or defect from
this migration** rather than answered in the abstract. That is deliberate: an
interviewer hearing the textbook answer to "why didn't my transaction roll back"
learns you've read the docs; one hearing it tied to twelve `COMMIT`s in a single
package learns you've debugged it. Where an answer is genuinely generic, the
anchor is the honest part — say what you actually did, not what you'd do in
theory.

Two answers deliberately cross-reference each other and should be read as a
pair: **J2** (connection pool sizing) and **N1** (virtual threads). N1 supersedes
J2's reasoning without changing its conclusion, and the follow-up is likely.

**Contents**

- [A. Migration strategy](#a-migration-strategy--decision-making)
- [B. Concurrency & idempotency](#b-concurrency--idempotency)
- [C. Transactions & Spring internals](#c-transactions--spring-internals)
- [D. PostgreSQL & the Oracle port](#d-postgresql--the-oracle-port)
- [E. Persistence & ORM](#e-persistence--orm-choices)
- [F. Caching & Redis](#f-caching--redis)
- [G. Kafka & event streaming](#g-kafka--event-streaming)
- [H. Security & Okta](#h-security--okta)
- [I. Flyway & schema evolution](#i-flyway--schema-evolution)
- [J. Scaling scenarios](#j-scaling-scenarios)
- [K. Frontend](#k-frontend)
- [K2. Legacy code archaeology & remediation](#k2-legacy-code-archaeology--remediation) ← *strongest material*
- [N. Stack-specific deep dive](#n-stack-specific-deep-dive) ← *Java 21, Aurora, EKS, Debezium, jOOQ*
- [L. Behavioural & judgement](#l-behavioural--judgement)
- [M. Questions to ask them](#m-questions-to-ask-them)

---

## A. Migration strategy & decision-making

**A1. You had a working system. Why migrate at all?**

*Tests: whether you migrate for reasons or for fashion.*

Not because PL/SQL is old — because the architecture had specific, measurable
costs. Three concrete ones: (1) business logic in the database could not be
unit-tested, so a race condition in inspection completion survived four fix
attempts over 13 months; (2) synchronous `UTL_HTTP` calls inside database
transactions coupled transaction duration to third-party latency, so a slow
partner degraded database-wide concurrency; (3) one master-data read endpoint was
performance-tuned three separate times because there was nowhere to cache it.

Those are architectural limits, not code-quality opinions. If the system had
been well-factored, testable PL/SQL with no external calls, "it's Oracle" would
not have been a sufficient reason.

---

**A2. Why strangler fig rather than a rewrite-and-cutover?**

*Tests: risk reasoning; whether you understand what makes the choice.*

The deciding factor was that **we did not know all the business rules.** Ninety
changelog entries over five years encoded logic documented nowhere else. If you
cannot enumerate the requirements, you cannot validate a rewrite before shipping
it — so the only safe validation is running both implementations against real
traffic and diffing.

That is impossible with big-bang and awkward with vertical slices (which still
cut through shared tables). Strangler fig makes the blast radius one endpoint
and the rollback a routing change.

What it cost: 6–9 months of two live systems, CDC infrastructure, reconciliation
jobs, and engineers holding "which system owns this row right now" in their
heads. We bounded that with an explicit write-ownership table — every table has
exactly one writer at any moment, never ambiguous.

If the rules *had* been documented and a weekend freeze acceptable, big-bang
would have been the better engineering call, and CDC would have been
over-engineering.

---

**A3. How did you sequence 83 endpoints?**

*Tests: whether you understand data ownership vs URL structure.*

By the **write-ownership graph**, not the URL hierarchy. The constraint: two
systems must never write the same table concurrently, because CDC cannot
reconcile conflicting writes deterministically.

`xxvps_insp_details` is written by three endpoints — save-details,
complete-inspection, and bt-actuals. All three must migrate as one atomic group
even though that makes that phase large. Splitting them by URL would have put
two writers on one table.

Beyond that: read-only master data first (proves the stack at near-zero risk and
delivers the caching win immediately), then complex reads, then writes, with
`complete-inspection` deliberately last and alone because it is the riskiest
endpoint in the system.

---

**A4. Dual-write or CDC? Defend it.**

*Tests: whether you know dual-write is a correctness problem, not a style one.*

CDC, and dual-write was rejected on correctness rather than convenience.
Application-level dual-write is two independent commits with no shared
atomicity. A crash between them leaves permanent divergence **with no way to
determine which store is right** — you don't get an error, you get two
databases quietly disagreeing forever. Making it correct requires XA, which is
operationally toxic and unavailable through ORDS anyway.

Log-based CDC reads the *committed* redo stream, so it inherits the source
database's own atomicity guarantee rather than trying to reconstruct one.

Costs accepted: Debezium is real infrastructure with real failure modes
(connector death, offset loss, snapshot restarts). Partly justified because we
needed Kafka anyway for eventing, so the marginal cost was a connector, not a
platform. And a continuous reconciliation job comparing per-hour row counts and
checksums, because CDC without verification is faith, not engineering.

One caveat I'd raise unprompted: on Oracle **ATP**, LogMiner-based Debezium may
be restricted. That needed validating in week one, because it was the single
largest schedule risk. The fallback — a `LAST_UPDATE_DATE` watermark poller —
can't capture hard deletes, which happens to be acceptable here because the
schema uses soft deletes throughout.

---

**A5. Six months in, leadership wants it done in three. What do you cut?**

*Tests: prioritisation under pressure; whether you protect the right things.*

I'd cut **scope**, not **safety**. Specifically, in this order:

1. Defer low-traffic domains — parts history, print sheet, photo gallery can stay on ORDS indefinitely. They're leaf endpoints with no write conflicts.
2. Keep more logic in PL/pgSQL rather than porting to Java where it's already working and set-based. Ugly but functional.
3. Reduce shadow-testing windows on genuinely low-risk read-only endpoints from 7 days to 2.

What I would not cut, and would put in writing: the shadow-test period on
`complete-inspection` and the estimate/approval endpoints. Those create
financial records, and one of them contains a bug that four previous fixes
missed. Shipping those without evidence trades a schedule risk for a
correctness risk on money — a bad trade, and the kind that ends up in a
post-mortem.

If that's not acceptable, the honest answer is that the date moves or the scope
does, and I'd rather have that conversation in month six than in month nine.

---

**A6. How did you decide what stays in the database vs moves to Java?**

*Tests: whether "hybrid" means a rule or a shrug.*

A written rule, because otherwise hybrid degenerates into "wherever the author
felt like." PL/pgSQL only if **all three** hold: it's set-based over >1,000 rows
or would need >3 round trips in a loop; it has no external I/O and no branching
on non-database state; and it shows a measured ≥30% latency benefit on
production-shaped data. Otherwise Java. When in doubt, Java.

In practice that left under ten functions. The bulk read that had been
performance-tuned three times stayed in the database — pure set-based master
data, and the round-trip cost was demonstrated, not assumed. The inspection
workflow moved to Java, because it branches on user role, configuration and
time, and needs unit tests — that's where the race condition had been hiding.

The objection to database logic is untestability, so we answered it directly:
pgTAP under Testcontainers, same pipeline, same merge gate as the Java tests.
The functions live in Flyway **repeatable** migrations, so they're edited in git
like ordinary source and redeploy on checksum change.

---

## B. Concurrency & idempotency

*The strongest section. Most of it traces to one real defect.*

**B1. Two users click "Complete Inspection" at the same moment. Walk me through it.**

*Tests: the core competency. Answer with the real bug.*

I'll answer with what the legacy code actually did, because it's instructive.

The intent was a compare-and-swap — flip a flag from `'N'` to `'I'`, and only
the winner proceeds:

```sql
open GET_INSP_HDR_ID(...);  fetch ... into lv_insp_hdr_id;
if GET_INSP_HDR_ID%found then                      -- (A)
    UPDATE xxvps_insp_hdr SET INSPECTION_COMPLETE_FLAG='I'
     WHERE INSPECTION_COMPLETE_FLAG='N'            -- (B) correct predicate
       AND inspection_hdr_id = lv_insp_hdr_id;
    commit;
    v_insp_comp_flag := 'Y';                       -- (D) always 'Y'
```

The predicate at (B) is right. The bug is at (A): it tests whether *the cursor
found a header*, not whether *the update won*. Both racers find the header, both
take the branch, both set the success flag. The first update matches one row, the
second matches **zero** — and nobody looks. Both proceed to create an estimate.

That is the reported symptom: "Inspection complete sometimes creating multiple
estimates." It was patched four times — v5.51, v5.53, v5.53a, v5.54 — across 13
months. Each attempt added machinery *around* the guard without testing the
guard. `SQL%ROWCOUNT` is used 11 times elsewhere in the same package, so the
idiom was known; it was simply an unchecked return value.

The fix:

```java
int claimed = repo.compareAndSwapCompletionState(id, NOT_STARTED, IN_PROGRESS, ...);
if (claimed == 0) throw new DuplicateCompletionException();   // → 409
```

Why that's atomic with no explicit lock: a single `UPDATE ... WHERE` takes a row
lock for the statement's duration. Under READ COMMITTED, when the second
transaction reaches the locked row it blocks; when the first commits, the second
**re-evaluates its WHERE against the new committed row version**. The state is
now `IN_PROGRESS`, the predicate fails, zero rows. Exactly one winner, guaranteed
by the engine.

There was a second defect worth mentioning: the `commit` happened *before* the
work completed, so a session death stranded the flag at `'I'` and the vehicle
could never be completed again — the compensating reset lived only in an
exception handler that doesn't run if the session dies. So the CAS predicate also
accepts a claim whose lease has expired:

```sql
WHERE completion_state = 'NOT_STARTED'
   OR (completion_state = 'IN_PROGRESS' AND completion_lease_expires_at < now())
```

Five-minute lease, reclaimable, with an owner token so a slow original owner
detects it lost the lease rather than double-writing.

---

**B2. Doesn't Oracle re-evaluate the WHERE clause the same way? So why did it fail?**

*Tests: whether you actually understand the bug or memorised a story.*

Correct, and that's the point — Oracle's behaviour was never the problem. The
`WHERE` clause was always doing its job, and the update genuinely did match zero
rows for the loser. The failure was purely that the code never inspected the
result. This wasn't a database-semantics misunderstanding; it was an unchecked
return value, which is why more code around the guard never helped.

I find that a useful distinction to draw generally: a lot of "concurrency bugs"
are actually ordinary error-handling bugs wearing a concurrency costume.

---

**B3. You have idempotency keys and a CAS. Isn't that redundant?**

*Tests: whether you can distinguish two different failure modes. A common trap.*

No — they defend against different things, and conflating them is where designs
go wrong.

**Idempotency keys** handle *the same logical request arriving twice*: a
double-click, or a client that timed out and retried. The correct response is to
**replay the original result** — the caller should see the 200 and the estimate
id they'd have seen the first time.

**CAS** handles *different requests attempting the same transition*: two
different users, two different keys, genuinely concurrent. The correct response
to the loser is **409** — not a replay, because it wasn't their operation.

Neither alone suffices. Keys alone wouldn't have fixed the real bug, because the
two racing requests had different keys and were legitimately distinct. CAS alone
would return 409 to a client that merely retried after a network timeout, when
the honest answer is "that already succeeded, here's the result."

---

**B4. Design the idempotency layer.**

*Tests: depth on a topic most candidates handle superficially.*

Table keyed `(idempotency_key, endpoint)` — scoped by endpoint so a client can
reuse a request id across operations of one user action; plus `user_subject` so
one user can't replay another's response, `request_hash`, `state`,
`response_status`, `response_body`, `expires_at`.

Algorithm: claim with `INSERT ... ON CONFLICT DO NOTHING` — atomic, exactly one
caller gets the row. If the claim fails, load the existing record and branch:

- request hash differs → **422**. Same key, different payload is a client bug; never guess which one they meant.
- state `IN_PROGRESS` → **409 + Retry-After**. Someone is mid-flight.
- state `COMPLETED` → replay the stored status and body verbatim.

The subtle part, and where the real interview value is: **the record and the
business work must commit together.** If the record commits first and the work
fails, the key is permanently marked done for an operation that never happened,
and every retry replays a fabricated success. If the work commits first and the
record fails, the retry re-executes. So the claim runs *inside* the use case's
transaction.

The consequence I'd volunteer: on rollback the claim disappears too, so a retry
re-executes — correct, since the work didn't happen, but it means the table
records *outcomes*, not *attempts*. The alternative (`REQUIRES_NEW` for the
claim) leaks in-progress rows on rollback and needs a reaper anyway.

Required on anything creating financial records; missing key there returns 400,
not a silent pass. Fail closed. TTL 24h with a cleanup job — unattended, this
becomes one of the largest tables in the database.

---

**B5. Optimistic or pessimistic locking?**

*Tests: whether you have a decision framework or a favourite.*

Depends on conflict probability and the cost of blocking. My actual table:

| Situation | Mechanism | Why |
|---|---|---|
| Two users edit one inspection | Optimistic `@Version` → 412 | Conflicts rare; blocking readers is worse than occasionally asking someone to reload |
| Two requests complete one inspection | **CAS + rowcount** | Winner must be decided server-side; a 412 asking them to retry would be wrong — the work is already done |
| Two pods run the nightly report | ShedLock | Cross-process mutual exclusion |
| Workers claiming pending items | `FOR UPDATE SKIP LOCKED` | Many workers, no contention, no double-processing |
| Approval balance check | `SELECT ... FOR UPDATE` | Correctness dominates; must block, not fail |

Optimistic locking was already implicit in the old system — the VBCS client sent
`If-Match` headers. So mapping it to JPA `@Version` **preserved an existing
contract** rather than inventing one; the ETag is just the version.

---

**B6. Distributed lock across services — Redis or Postgres?**

*Tests: whether you know Redlock is contested.*

Postgres advisory locks, in this system. We already have a strongly consistent
database in every request path, `pg_advisory_xact_lock` releases automatically at
transaction end (no orphaned locks from a crashed holder), and it costs no new
infrastructure.

Redis Redlock is legitimately contested — Kleppmann's critique is that it relies
on bounded clock drift and bounded pause times, and a GC pause or VM migration
longer than the lease lets two holders believe they own the lock simultaneously.
Redis's own docs acknowledge it isn't safe for correctness-critical use without
fencing tokens.

So: Redis locks for *optimisation* where a rare double-execution is harmless —
cache-stampede prevention is exactly that case, and we do use Redisson there.
Postgres advisory locks or a CAS for anything where double-execution is a
correctness bug.

And where possible, avoid the lock entirely: the CAS in B1 needs no distributed
lock at all, because the database row *is* the lock. That's usually the better
design.

---

**B7. Isolation levels — what did you use and what can still go wrong?**

READ COMMITTED, Postgres's default, deliberately not raised.

What it still permits: non-repeatable reads and phantoms within a transaction,
and lost updates if you read-modify-write without protection.

Why not raise it: `SERIALIZABLE` in Postgres uses SSI, which doesn't block but
*aborts* transactions with serialization failures under contention — so every
caller needs retry logic, and throughput drops. Targeted locking is cheaper than
blanket isolation. We use CAS and `@Version` at the specific points that need
guarantees, and leave the other 95% of queries unencumbered.

The concrete lost-update example from this domain: two users load an estimate
showing $500, each adds a $100 line, each writes back a total computed from
their stale read. Second write wins, one line's cost vanishes. `@Version`
catches it — the second flush finds the version changed and throws. That's what
the 412 in the API is for.

---

**B8. Same email sent twice to a manager. Debug it.**

*Tests: reasoning across an async boundary.*

Ordered by likelihood:

1. **Consumer rebalance mid-processing.** Processing exceeded `max.poll.interval.ms` (5 min default), the broker declared the consumer dead, reassigned the partition, and the offset was never committed — so the new owner reprocessed. Check rebalance logs and handler duration percentiles.
2. **Auto-commit enabled.** Offsets advance on a timer regardless of success; a crash mid-batch reprocesses. We set `enable-auto-commit: false` with manual ack after processing for exactly this reason.
3. **The dedupe table isn't being consulted**, or the event id isn't stable across redeliveries — if the id is generated at *publish* time rather than carried from the outbox row, retries produce new ids and dedupe silently never matches.
4. **Two consumer groups** both subscribed, e.g. a leftover group id from a deployment or a per-pod group used where a shared one was intended.

The structural fix is the `processed_event` table keyed on
`(consumer_group, event_id)` with the id originating in the outbox row so it's
stable across every redelivery.

And the honest caveat: marking-then-sending gives at-most-once for the side
effect — a crash between mark and send loses an email. We chose that direction
deliberately, because a duplicate financial-approval notification is worse than
a missing one. For an audit trail you'd mark *after* and accept duplicates.
There is no distributed transaction with SES; you pick which failure you prefer
and say so.

---

## C. Transactions & Spring internals

**C1. `@Transactional` on a private method. What happens?**

Nothing. Spring's proxy-based AOP can only intercept externally-invoked public
methods. Same failure for a public method called from within the same class —
`this.doWork()` bypasses the proxy entirely and the annotation is silently
inert. No warning, no error; it just doesn't work.

Fixes: move the method to a different bean (preferred — it usually indicates a
missing collaborator), self-inject, use `TransactionTemplate`, or switch to
AspectJ weaving.

I'd flag *why* we codified this as an explicit rule rather than trusting people
to know it. It's the same failure shape as the two worst defects we migrated
away from: a guard that **looks** present, does nothing, and fails silently. The
legacy compare-and-swap tested `cursor%FOUND` instead of `SQL%ROWCOUNT`, so it
read like a race guard and wasn't one. The `WHEN OTHERS` blocks read like error
handling and swallowed everything. An inert `@Transactional` is the Java version
of exactly that pattern — visually reassuring, functionally absent, and invisible
in code review.

So we banned self-invocation of transactional methods with an ArchUnit test
rather than a style guide. After spending a migration untangling silent guards,
adding a new class of them was not acceptable.

---

**C2. Why didn't my transaction roll back?**

Almost always: it threw a **checked** exception. Spring rolls back on
`RuntimeException` and `Error` by default, not checked exceptions — so a checked
exception propagates while the transaction **commits**. Fix with
`rollbackFor = Exception.class`, or make domain exceptions extend
`RuntimeException`, which is what we did.

Other causes: the exception was caught and swallowed inside the transactional
method; the proxy was bypassed (C1); or `PROPAGATION_REQUIRES_NEW` put the
failure in a different transaction than expected.

Worth noting the legacy version of this bug: the PL/SQL had `WHEN OTHERS` blocks
that swallowed everything without re-raising, so a failed insert left a NULL key
and processing continued on corrupt state, returning 200. Same class of bug,
different language.

---

**C3. Explain propagation levels and where you used them.**

`REQUIRED` (default) — join or create. Used almost everywhere; one use case, one
transaction.

`REQUIRES_NEW` — suspend the outer, start an independent one. Commits or rolls
back separately. Considered for the idempotency claim; rejected because a
rollback would leave orphaned in-progress rows.

`MANDATORY` — must already be in a transaction, else throw. Useful on repository
methods to assert callers established a boundary.

`SUPPORTS`, `NOT_SUPPORTED`, `NEVER` — rare. `NEVER` is a good guard on
integration clients to enforce "no external calls inside a transaction," though
we enforce it architecturally with module boundaries and an ArchUnit test
instead.

`NESTED` — savepoints. Avoided; poor support and confusing semantics.

The reason I can be this specific about `REQUIRES_NEW` is that it's the natural
place to put the idempotency claim, and I worked through why it's wrong. If the
claim commits independently and the business work then fails, the key is
permanently marked done for an operation that never happened — every subsequent
retry replays a fabricated success. That's strictly worse than no idempotency
layer. So the claim runs in the caller's transaction and disappears on rollback,
which means the table records *outcomes*, not *attempts* (see **B4**).

Worth adding that the legacy system's problem was the opposite extreme: 12
commits in one package, five inside `complete_inspection` alone, so a single
logical operation was spread across five transactions with no way to recover a
partial failure. Propagation isn't an academic topic here — getting it wrong is
what that code did.

---

**C4. Where's your transaction boundary and why?**

The application service — the use-case layer. Not the controller: transaction
scope is a business concept, and tying it to HTTP makes the same operation
unreusable from a Kafka consumer or batch job. Not the repository: too fine, and
you get a transaction per statement with no atomicity across a use case. Not the
domain: it must not know a database exists.

The legacy system had this wrong in an instructive way — nine `COMMIT`s inside
one package body, several inside `complete_inspection` itself, with a comment
reading "keep existing behavior." One logical operation split across multiple
transactions means a mid-way failure leaves a state nobody intended and no way
to recover. That comment is diagnostic: they knew it was load-bearing and didn't
feel safe changing it.

---

**C5. `LazyInitializationException` in production. Why, and what's the real fix?**

An entity was loaded, the transaction closed, and a lazy association was touched
afterwards — typically during JSON serialization in the controller.

The tempting fixes are wrong: `spring.jpa.open-in-view=true` (on by default,
which is why people don't hit this in dev) keeps the session open for the whole
request, holding a connection through view rendering and hiding N+1 problems
until load testing. `FetchType.EAGER` fixes one site and pessimises every other
query against that entity.

The real fix is to **fetch what you need explicitly** — `@EntityGraph`, a
`JOIN FETCH` query, or a projection — and map to a DTO *inside* the transaction
so nothing lazy escapes. We set `open-in-view=false` explicitly, which turns
these into loud failures in development rather than quiet connection-hold
problems in production.

That setting mattered more than usual on this project. The read path we were
replacing was a single set-based PL/SQL call, and the inspection tree is header
→ ~40 steps → ~3 operations each → ~2 parts each. With `open-in-view` on,
lazy-loading that graph during serialization would have produced roughly 400
queries and *worked* — passing every functional test while being far slower than
the procedure it replaced. The migration's whole credibility rested on not
regressing latency, so we needed that failure to be loud. Turning it off, plus a
test asserting query counts on the critical reads, is how we made an N+1 break
the build instead of the SLO (see **E2**).

---

## D. PostgreSQL & the Oracle port

**D1. Nastiest Oracle→Postgres difference you hit?**

Empty string. In Oracle `'' IS NULL` is true; in Postgres it's false. The legacy
code is saturated with `NVL(col,'N') = 'N'` — the idiom for "null or N counts as
not-deleted."

After migration a column holding `''` makes `COALESCE('','N')` return `''`, not
`'N'`, so a row Oracle *included* is now *excluded*. No error, no warning —
different results. On soft-delete flags that means silently hiding live data.

Three mitigations, all applied: normalise `''`→`NULL` in the landing→core
transform; `CHECK (col <> '')` so the state can't recur; and a differential test
asserting row-count parity per predicate.

The related trap: `delete_flag <> 'Y'` looks like a faithful translation but
evaluates to NULL for NULL flags, excluding them — where the Oracle version
included them. Correct form is `IS DISTINCT FROM`. Better still, make the column
`boolean NOT NULL DEFAULT false` and delete the problem class.

---

**D2. PL/SQL used autonomous transactions for error logging. Postgres has none. What did you do?**

Real blocker — the error logger is called 73 times, including from handlers that
then re-raise, so those log rows need to survive the rollback.

Options: `dblink` back to itself (works, but a connection per log write, fragile);
`pg_background` (unavailable on Aurora); or move logging out of the database.

We moved it to the application tier — structured JSON to stdout, shipped to
CloudWatch/OpenSearch, correlated by trace id. Better than the original: logs
become searchable, correlate with the HTTP request and downstream Kafka events,
and stop competing with business transactions for database I/O.

That's a case where a migration constraint forced an improvement, which I think
is worth noticing — the absence of the feature was a better outcome than the
feature.

---

**D3. How do you test a stored procedure?**

pgTAP running under Testcontainers in the same CI pipeline as the Java tests,
gating the same merge. Each test opens a transaction, inserts fixtures, asserts,
and rolls back.

This matters because untestability is the strongest argument against database
logic, and it's usually accepted as inherent. It isn't. We also put functions in
Flyway **repeatable** migrations (`R__`), so they're edited in git like ordinary
source and redeploy automatically when the checksum changes — which removes the
other standard objection, that database code is deployed by hand-run DDL rather
than by artifact.

---

**D4. Partitioning — how, and what breaks?**

Range partition on `created_at`, monthly, `pg_partman` for rolling creation,
detach to cold storage after 24 months.

Two things that catch people:

The partition key **must** be part of the primary key. That changes the PK shape,
which changes every foreign key referencing the table — so it's a
migration-time decision, effectively impossible to retrofit cheaply on a large
live table.

Partitioning only helps if queries **filter on the partition key**. A lookup by
`inspection_hdr_id` alone scans every partition and is *slower* than the
unpartitioned table. So repositories pass a date range wherever one exists;
where they genuinely can't, we accept the scan and rely on per-partition
indexes. Partitioning is not a general performance feature — it's a data
lifecycle feature that also helps queries aligned to the key.

---

**D5. `EXPLAIN ANALYZE` shows a sequential scan on a large table. Walk me through it.**

First: is it wrong? A seq scan returning 40% of a table is the correct plan —
random I/O per row would be worse. Only chase it if selectivity is genuinely
high.

Then, in order:

1. **Is there a usable index?** Check column order — a composite on `(a,b)` serves `WHERE a=` and `WHERE a= AND b=`, but not `WHERE b=` alone.
2. **Is the index unusable due to a function or type mismatch?** `WHERE upper(code)='X'` can't use an index on `code` — needs an expression index. `WHERE bigint_col = '123'` may cast and skip the index.
3. **Are statistics stale?** Compare `EXPLAIN`'s estimated vs actual rows. Order-of-magnitude divergence means `ANALYZE`, or raise `default_statistics_target` on a skewed column.
4. **Is the cost model mis-tuned?** `random_page_cost` defaults to 4.0, calibrated for spinning disks. On NVMe/gp3 it should be ~1.1; the default systematically over-penalises index scans.
5. **Correlated columns?** The planner assumes independence, so `WHERE org=X AND site=Y` underestimates when they're correlated. `CREATE STATISTICS` fixes it.

I'd verify with `EXPLAIN (ANALYZE, BUFFERS)` and look at actual vs estimated
rows first — that ratio localises the problem faster than anything else.

---

**D6. Vacuum, bloat, and transaction ID wraparound.**

Postgres MVCC leaves dead tuples on update/delete; autovacuum reclaims them.
When it can't keep up you get bloat — tables and indexes larger than their live
data, so more pages read for the same rows.

Main causes: long-running transactions (vacuum cannot remove tuples still
visible to *any* open snapshot — one forgotten `BEGIN` in a session blocks
cleanup across the whole database), very high update rates, and autovacuum
thresholds tuned for small tables.

For high-churn tables — our outbox and idempotency tables especially — lower
`autovacuum_vacuum_scale_factor` to 0.01 from the 0.2 default so it triggers at
1% dead rather than 20%.

Wraparound: transaction ids are 32-bit and must be frozen before the 2-billion
horizon or the database shuts down to protect data. Monitor
`age(datfrozenxid)`; alarm well before `autovacuum_freeze_max_age`. It's rare and
catastrophic, which is a bad combination — it belongs on a dashboard, not in
folklore.

For the outbox specifically, the better answer is that rows are deleted after
publish, so the table stays small — but that makes aggressive autovacuum settings
*more* important, not less, because it's pure churn.

Two things make this concrete rather than theoretical on this system. First, the
long-transaction hazard is not hypothetical — Debezium's default initial snapshot
holds exactly the kind of long-running read that blocks cleanup database-wide,
which is one of the reasons we use incremental snapshots (**N6**). Second, we
inherited a partitioning decision that helps here: `inspection_detail` is range
partitioned by month and detached after 24 months, so the historical bulk is
never vacuumed at all — old partitions are read-only and eventually detached
rather than continuously maintained. Partitioning is usually pitched as a query
optimisation; on a high-churn table its vacuum story is at least as valuable.

---

## E. Persistence & ORM choices

**E1. Hibernate, jOOQ, or plain JDBC?**

All three, chosen per access pattern. The one-line version: **ORM for writing
object graphs, SQL for reading result sets.** Most ORM pain comes from using it
for the second.

- **JPA/Hibernate** — writes to aggregates and simple CRUD. Gives dirty checking, cascades, and `@Version` optimistic locking, which is how we implement the pre-existing `If-Match` contract.
- **jOOQ** — complex reads, reporting, window functions, recursive CTEs. Type-safe SQL verified against the schema at compile time. The legacy report used `RANK() OVER (...)`; that translates directly instead of being contorted into JPQL.
- **JdbcClient** — invoking PL/pgSQL functions.

The trade-off: three ways to reach the database, so the team needs a rule or it
becomes inconsistent. The rule above is that rule, and it's short enough to
actually hold.

---

**E2. Prove you didn't reintroduce N+1 by moving logic out of the database.**

This was the main technical objection to the migration and deserved a real
answer.

The inspection read is header → ~40 detail steps → ~3 operations each → ~2 parts
each. Naive lazy loading is 1 + 40 + 120 + 240 ≈ **400 queries**. At 1ms RTT
that's 400ms of pure network — worse than the PL/SQL it replaced.

So that path uses jOOQ `MULTISET`, which nests the collections into **one**
round trip with compile-time typing. We also disabled `open-in-view` so
accidental lazy loading fails loudly in development instead of silently in
production, and added a test asserting query counts for the critical read paths
so a regression breaks the build rather than the latency budget.

The general principle: moving *branching* out of the database is fine; moving
*data access patterns* out is what costs you. Keep the query set-based, move the
`IF` statements.

---

**E3. `save()` on an entity with a set ID does an extra SELECT. Why?**

`JpaRepository.save()` calls `merge()` for non-new entities, which loads the
current row to compute the diff. With a database-generated ID, "new" is detected
by a null ID — so an entity carrying an assigned ID is treated as detached and
triggers a SELECT before the INSERT.

Fixes: implement `Persistable` and override `isNew()`; use a `@Version` field
(null version ⇒ new); or use `EntityManager.persist()` directly when you know
it's new. Relevant here because migration inserts carry explicit legacy IDs, so
the naive path doubles the query count on bulk loads.

---

## F. Caching & Redis

**F1. What did you cache, and — more interestingly — what did you refuse to cache?**

The rule first: **cache reference data — slow-changing, shared, not
authoritative for a write decision. Never cache transactional state a write
decision reads.**

Cached: inspection step master, lookup values, work areas, operations,
organization config, JWKS, user→role mappings. The step-master case was the
clearest win — that endpoint had been SQL-tuned three separate times because
there was nowhere to cache master data that's identical for every user in an
organization and changes monthly.

Refused: inspection completion state, estimate totals, approval status, vehicle
status. Completion state is precisely what the race condition in B1 contends on —
caching it would reintroduce the bug we migrated to fix. Estimate totals are
financial and need read-your-own-writes.

Being able to name the refusals, and say *why* using the race as the example, is
the substance of the answer. A cache hit ratio is not an architecture.

---

**F2. Why two levels?**

Caffeine in-process (~100ns, zero network) in front of Redis (~1ms, shared).
Master data is read many times per request, so eliminating the network hop
matters; Redis exists so a cold pod doesn't stampede the database and so
invalidation is shared across pods.

One non-obvious rule: **L1 TTL must be shorter than L2 TTL.** Otherwise a pod
serves data outliving the shared entry and pods disagree for longer than the
invalidation window.

---

**F3. Master data is edited. How does every pod find out?**

TTL alone means up to an hour of staleness. So a `MasterDataChanged` event on
Kafka, with **each pod as its own consumer group** — that's the detail that
matters. With a shared group only one pod receives the message and the others
keep serving stale L1 entries. A per-pod group id makes the topic behave as
broadcast.

Redis entries are deleted by key; L1 invalidated in-process. Key prefix carries a
version (`carli:v1:`) so bumping it invalidates everything at once without
`KEYS`/`FLUSHDB` — never run `KEYS` on production Redis, it's O(N) on a
single-threaded server.

---

**F4. Cache stampede — what is it and how do you handle it?**

A hot key expires and every concurrent request misses simultaneously, so all of
them hit the database at once. The cache was absorbing that load; for one moment
it isn't.

Handled with a Redisson lock per key: one loader repopulates, everyone else
waits briefly then re-reads. Note this is a legitimate use of a Redis lock —
double-execution here costs a duplicate query, not correctness, so Redlock's
safety caveats (B6) don't apply.

Alternative worth naming: probabilistic early expiration, refreshing with
increasing probability as TTL approaches. No lock, spreads refreshes naturally,
but non-deterministic. The lock is easier to reason about, so we took it.

Related: **cache penetration** — repeated requests for keys that don't exist
bypass the cache entirely, which is a cheap DoS. Negative caching with a short
TTL, applied selectively on endpoints taking user-supplied identifiers.

---

**F5. Redis goes down at 2pm. What happens?**

Latency rises; correctness doesn't change. The cache is strictly an
optimisation, and that's enforced rather than hoped for: a `CacheErrorHandler`
turns Redis errors into cache misses (logged, metered) so requests fall through
to the database, plus a circuit breaker so we stop dialling a dead Redis on
every request.

And we test it — a chaos test blackholes Redis and asserts the API still returns
correct results with degraded latency. Otherwise "the cache is optional" is a
claim, not a property.

Two related configuration points: `maxmemory-policy allkeys-lru` for a pure
cache, never `noeviction` (writes start failing). And BFF sessions live in a
**separate** Redis instance, because those aren't reconstructible — mixing
durable state into an LRU cache means sessions get evicted under memory pressure
and users get logged out at random.

---

## G. Kafka & event streaming

**G1. Why the outbox pattern? Why not just publish after commit?**

Because there's no ordering of "commit" and "publish" that's correct — this is
the dual-write problem.

Publish before commit and the commit fails: you've announced something that
never happened, and downstream creates work for an estimate that doesn't exist.
Commit before publish and the publish fails: the estimate exists and nobody is
notified, so the manager never approves it and the vehicle stalls. `try/catch`
doesn't help; the failure window is *between* the two operations. XA would work
in theory and is operationally unacceptable.

The outbox makes the event part of the transaction — insert an `outbox` row in
the same transaction as the state change, one commit, event and state now
inseparable. Debezium tails the WAL and publishes. The event exists **iff** the
transaction committed.

Cost: at-least-once delivery, so consumers must be idempotent. That's a
requirement we have anyway because retries and rebalances exist.

The fallback if Debezium isn't available: a polling relay using
`SELECT ... FOR UPDATE SKIP LOCKED LIMIT 100`, publish, delete. Same guarantee,
more latency, more database load — and `SKIP LOCKED` is what makes it safe to run
on every pod concurrently.

---

**G2. How did you choose the partition key?**

`org:stockNumber` — the vehicle.

Kafka guarantees ordering **within a partition only**. Keying by vehicle puts
every event for one vehicle in one partition, so `InspectionStarted` →
`InspectionCompleted` → `EstimateCreated` arrive in order for that vehicle.
Events for different vehicles have no ordering relationship, which is correct —
they're independent.

Round-robin keying would let `EstimateCreated` be processed before
`InspectionCompleted`, and the consumer would see an estimate for an inspection
it believes isn't finished.

The trade-off: a hot key means a hot partition. Here it can't happen — a vehicle
is worked by one technician at a time, so per-vehicle volume is inherently
bounded. In a system where one key could dominate, you'd key coarser and handle
ordering in the consumer.

And partition count is semi-permanent: **increasing partitions changes
key→partition mapping**, so previously-ordered keys split across partitions and
ordering breaks for in-flight data. Size for peak from the start.

---

**G3. Consumer lag is growing. Diagnose it.**

Is it lag or a stall? Flat lag with zero throughput is a stopped consumer
(crash-loop, rebalance storm, poison pill); steadily rising lag with healthy
throughput is under-capacity.

For under-capacity: raise concurrency up to the partition count — **you cannot
have more useful consumers in a group than partitions**, so if you're already at
parity you must add partitions (with G2's caveat) or make the handler faster.
Usually the handler is slow because it's doing synchronous I/O per message, so
batch the database writes.

For a stall: check rebalance frequency. If processing exceeds
`max.poll.interval.ms` the broker evicts the consumer, reassigns, and the work is
redone — producing both lag and duplicates. Either speed up the handler, reduce
`max-poll-records`, or raise the interval deliberately.

For a poison pill: one unprocessable message on a keyed partition **blocks every
subsequent message for that key**. That's why classifying non-retryable
exceptions (deserialization, validation) matters more than the retry count —
those go straight to the DLQ instead of retrying three times and delaying the
partition.

---

**G4. Do you use exactly-once semantics?**

No, deliberately, and the reasoning is the answer.

Kafka's transactions give exactly-once *within* Kafka — consume, process,
produce, atomically. Our side effects are **external**: SES emails, partner HTTP
calls. Kafka transactions cannot cover those, so exactly-once inside Kafka plus
an at-least-once email is still an at-least-once email. It also costs throughput
and adds failure modes, notably hanging transactions blocking `read_committed`
consumers.

At-least-once delivery plus idempotent consumers achieves the same observable
outcome more cheaply, and we need consumer idempotency regardless.

The principle: **exactly-once delivery is impossible across system boundaries;
exactly-once processing is achievable by making effects idempotent.** Anyone
claiming exactly-once delivery to an email provider is describing something that
can't exist.

---

**G5. Design the notification flow for "notify the manager when inspection completes."**

Producer side: `complete-inspection` writes state and an outbox row in one
transaction. Debezium publishes to `carli.inspection.events.v1`, keyed by
vehicle.

Consumer side, in order: check the dedupe table; resolve recipients (role + org
+ shift — a manager at one site shouldn't be paged for another's vehicle); check
user notification preferences; render the template; send via SES; record in a
notification log.

Failure handling: exponential backoff with jitter, 3 attempts, then DLQ with an
alarm on depth > 0 and a replay tool.

The design decision worth surfacing: recipient resolution belongs in the
**consumer**, not the producer. The producer publishes a domain fact —
"inspection completed" — not a delivery instruction. That way adding "also
notify the parts team" is a consumer change with no touch to the transactional
write path. Putting recipients in the event would couple business workflow to
notification policy and make every routing change a change to the riskiest code
in the system.

For the scheduled variant — the nightly CSV to ops — a `@Scheduled` job with
**ShedLock**. Without a distributed lock, `@Scheduled` fires on every pod and
every manager gets N copies. Classic move-to-Kubernetes bug.

---

## H. Security & Okta

**H1. Walk me through Authorization Code + PKCE.**

Client generates a random `code_verifier`, sends `code_challenge = S256(verifier)`
on the authorize request. User authenticates at Okta. Okta redirects back with a
short-lived `code`. Client exchanges code + **verifier** at the token endpoint;
Okta hashes the verifier and compares to the stored challenge. Match → tokens.

PKCE binds the code to the client instance that started the flow, so an
intercepted code is useless without the verifier. `state` is separate and
defends against CSRF on the redirect.

Not implicit flow: deprecated in OAuth 2.1, tokens in the URL fragment leaking
into history and `Referer`, no refresh token, no client authentication.

Context worth giving, because it explains why we were rigorous about a flow most
teams configure once and forget: we were replacing **no authentication at all**.
Identity was an HTTP header — `userName: someone@carvana.com` — written straight
into `CREATED_BY` and used for attribution on estimate approvals. Any caller who
could reach the endpoint could be anyone.

That changes how you roll out. We couldn't flip from an unauthenticated header to
enforced JWT in one release, because nothing told us who was actually calling the
API — 64 ORDS modules and five years of history means there is always a forgotten
scheduled job. So authentication migrated in three stages ahead of everything
else: validate-if-present while still trusting the header, then require a token
but only warn on mismatch, then enforce. The shadow stage existed purely to
enumerate callers (see **H5**).

---

**H2. Where do you store tokens in a SPA? This is contested — defend your choice.**

`localStorage` is the common answer and it means any XSS — including one in a
transitive npm dependency — reads the token and exfiltrates it.

We used a BFF: access token held server-side, session cookie to the browser,
`HttpOnly; Secure; SameSite=Strict`. The token is unreachable from JavaScript.

Justified by the threat model specifically: this application authorises vehicle
repair spend through `Approver` and `CentralApprover` roles, so token theft is
direct financial loss. The BFF costs one hop (~2–5ms) and a stateful session
store, which is cheap against that.

For a read-only internal dashboard I'd accept an in-memory token with silent
refresh and skip the BFF — and I'd say so rather than pretend one answer is
universally right. What I wouldn't accept for either is `localStorage`.

Note the tiers have different CSRF answers, which sometimes reads as an
inconsistency: the API is stateless and Bearer-authenticated, so CSRF doesn't
apply and protection is off. The BFF uses a session cookie, so CSRF protection
is **on**. Two tiers, two correct configurations.

---

**H3. Everything a resource server must validate on a JWT.**

Signature against JWKS; **`alg` pinned** to RS256; `iss` matches your Okta org;
`aud` contains this API; `exp`/`nbf` with bounded clock skew (~60s); `kid`
present in the JWKS.

Pinning `alg` is the one people miss, and it's the dangerous one — accepting
whatever the token declares enables `alg: none` and RS256→HS256 confusion, where
an attacker signs with the public key as an HMAC secret and a permissive library
validates it.

`aud` is the second most-missed: without it, a token minted for a different
service in the same Okta org is accepted here.

---

**H4. How do you revoke access immediately? JWTs are stateless.**

You can't, fully — that's the trade-off you accept for stateless validation. A
signed token stays valid until `exp` regardless of what happens in Okta.

Mitigations: short access-token lifetime (15 min), so the exposure window is
bounded; refresh-token revocation at Okta, which stops renewal; and for
genuinely urgent cases a Redis denylist of revoked `jti` claims checked per
request — which reintroduces a state lookup and is therefore reserved for
break-glass rather than routine use.

Being explicit that this is a trade-off rather than claiming instant revocation
is the point of the question.

---

**H5. The old system trusted a `userName` header. Why is that bad, and how did you migrate off it safely?**

It's unauthenticated identity. Any caller who can reach the endpoint can set it
to any value, and that value lands in `CREATED_BY` — so the audit trail on
financial approvals is decorative. There's no cryptographic binding between the
caller and the claimed identity.

Post-migration, identity comes from `jwt.sub` and the header is ignored.

The migration itself is the interesting part, because flipping authentication
and the API simultaneously produces an outage whose cause is ambiguous. So
authentication went first, in three stages: **shadow** (validate the JWT if
present, still trust the header, log every mismatch), **enforce-warn** (require
a valid JWT, use `jwt.sub`, warn on mismatch), then **enforce** (401 without a
token; a `userName` header raises a security event).

Shadow mode answers the question you cannot answer from a design document:
*which clients are actually calling this API?* In a system with 64 ORDS modules
and five years of history there is always at least one forgotten scheduled job.
Finding it in shadow mode costs a log line; finding it at cutover costs an
incident.

---

## I. Flyway & schema evolution

**I1. Why not run Flyway on application startup?**

With N replicas rolling, all N attempt to migrate. Flyway's advisory lock makes
that *safe* — one wins — but not *good*: the losers block on the lock during
startup, readiness probes time out, and a slow migration cascades into a failed
deploy. And an application rollback doesn't roll back the schema.

So: a Kubernetes `Job` that runs to completion before the Deployment rolls, with
`backoffLimit: 0` because a partially-applied migration needs a human, not a
retry loop. The app runs with `flyway.enabled=false` and
`hibernate.ddl-auto=validate` — never `update`, which causes silent schema
drift.

One detail: the migration job connects **directly** to the writer, bypassing
PgBouncer, because Flyway needs session-level advisory locks and those don't
survive transaction-pooling mode.

The decision that actually shaped our Flyway layout, though, was **repeatable
migrations for database functions**. We kept a small set of PL/pgSQL functions
where the work was genuinely set-based (ADR-001), and the strongest objection to
database logic — beyond testability — is that it gets deployed by someone running
DDL rather than by an artifact. Nobody knows which version is live. Putting
functions and views in `R__` files, which re-run whenever their checksum changes,
makes them ordinary source: edited in git, reviewed in a PR, deployed by the same
job as everything else. That convention is what let me argue for keeping any
logic in the database at all without reproducing the original system's deployment
problem.

---

**I2. Rename a column with zero downtime.**

Three releases, because during a rolling deploy old and new code run
simultaneously, so every intermediate schema state must satisfy both.

**Expand:** add the new column, dual-write both, read the old.
**Migrate:** backfill history, switch reads to the new column, keep dual-writing.
**Contract:** drop the old column.

Each release is independently rollback-safe. The temptation to compress this into
one `ALTER` is where zero-downtime deploys actually die.

Related hazards: `ADD COLUMN ... DEFAULT` is metadata-only in PG 11+ and fast,
but adding `NOT NULL` without a default rewrites the table under `ACCESS
EXCLUSIVE`. `CREATE INDEX` locks writes, so always `CONCURRENTLY` — which can't
run in a transaction, so the migration needs
`-- flyway:executeInTransaction=false`. And any `ALTER TABLE` queues behind
long-running transactions **and blocks everything behind it**, so set
`lock_timeout` first and retry rather than holding the queue.

---

**I3. Someone edited an already-applied migration. What now?**

Flyway fails validation on checksum mismatch, which is correct — it's telling
you the deployed schema may not match what the file now claims.

Never "fix" it by repairing the checksum to make the error go away; that
discards the only evidence. Instead: determine whether the edit reached any
environment. If it's local only, revert the file. If it's been applied
somewhere, write a **new** forward migration achieving the intended change and
revert the edited file to its applied content. `flyway repair` is for a genuinely
corrupted history table, not for silencing a legitimate warning.

The rule: applied migrations are immutable. Repeatable (`R__`) migrations are the
sanctioned exception, which is exactly why functions and views live there.

---

## J. Scaling scenarios

**J1. Traffic goes 10×. Where does it break first, and in what order?**

In the order I'd actually expect:

1. **Database connections.** Each pod holds a Hikari pool; 10× pods means 10× requested backends. Postgres forks a process per connection, so past the point the CPU can run them you add context-switching, not capacity. This breaks before CPU or memory. Fixed with PgBouncer in transaction mode multiplexing ~100 client connections onto ~20 server ones.
2. **Write contention on hot rows.** The CAS on inspection completion serialises per vehicle — fine, since different vehicles don't contend. But shared counters or a single sequence row would serialise globally.
3. **Cache stampede on expiry.** 10× the concurrency behind one expiring hot key.
4. **Kafka consumer lag**, if consumers aren't scaled with producers — and you can't scale past partition count.
5. **Only then** application CPU, which is the easiest to fix (HPA).

The point worth making: the app tier is the *easiest* thing to scale and the
last thing to break. Everyone reaches for horizontal scaling first, and in a
database-backed system that often makes the real bottleneck worse — more pods
means more connections.

---

**J2. How do you size the connection pool?**

Start from `(core_count × 2) + effective_spindles`, so ~16–20 for an 8-vCPU
Aurora writer — and that's **total across all pods**, not per pod. Ten pods at
20 each requests 200 backends and will hurt.

So: ~10 per pod, PgBouncer fanning down to ~20 server connections, and
`connection-timeout: 3000` to fail fast rather than queueing requests for 30
seconds behind an exhausted pool. `max-lifetime` just under Aurora's idle reap
so we recycle before it does.

The counter-intuitive part people get wrong: **more connections make throughput
worse** past saturation. A queue in the application with a small pool is better
than a queue inside the database, because at least you can observe and shed it.

PgBouncer's transaction mode breaks session-scoped features — `SET`, session
advisory locks, `LISTEN/NOTIFY`, server-side prepared statements — so
`prepareThreshold=0` on the JDBC URL, and Flyway connects directly.

> **If they follow up with "but you're on Java 21 — doesn't Loom change this?"**
> — see **N1**. Short version: virtual threads remove the *thread* constraint,
> not the *connection* constraint, so the sizing above is unchanged. What
> improves is where the queue forms and what it costs. Have that ready; it is
> the most likely follow-up to this question on a 2026 stack.

---

**J3. A user completes an inspection and immediately sees stale data. Why?**

Replica lag. The write went to the Aurora writer; the subsequent read was routed
to a replica that hadn't caught up. It's a guaranteed production bug in any
read-replica setup, not an edge case.

Our fix: after any write, pin that user's session to the writer for a short
window — tracked in Redis keyed on `jwt.sub`, 5-second TTL.

Alternatives and why not: "read from the writer within the same request" doesn't
help, because the re-read is a *separate* HTTP request. LSN-based waiting is
precise and correct but requires plumbing the LSN out to the client and back —
over-engineered for a 5-second window in an internal operations tool.

Also worth alarming on replica lag > 1s, because the mitigation assumes lag is
normally milliseconds.

---

**J4. 500 technicians hit "Save Inspection" simultaneously at shift change. Design for it.**

First, note the shape: 500 concurrent writes to **500 different vehicles**.
There's essentially no row contention — it's a throughput problem, not a locking
one. Recognising that changes the whole answer.

So: keep the transaction short (no external calls inside — that's the outbox),
batch the detail-row writes rather than one statement per row, and let the
connection pool queue. 500 concurrent requests against ~20 database connections
is fine if each transaction is 20ms; it's an outage if each holds a connection
through a 2-second partner HTTP call. That's the real reason D-3 mattered.

Add: HPA on the API tier, `connection-timeout` short so overload sheds rather
than piles up, rate limiting per user to stop a retry storm amplifying, and
idempotency keys so a client retry after a timeout doesn't double-write.

If there *were* genuine contention on a shared row — a per-site sequence, say —
I'd move it out of the transaction path entirely: allocate id blocks per pod, or
use a sequence with a cache, rather than serialising 500 writers on one row.

---

**J5. Month-end reporting queries are killing the OLTP database. Options?**

In increasing cost and effectiveness:

1. Route reads to a **replica** — `@Transactional(readOnly=true)`. Free, immediate, and correct for reports since they tolerate lag.
2. Set `statement_timeout` on the reporting role so a runaway query dies rather than starving OLTP.
3. **Materialised views** refreshed off-peak (`REFRESH ... CONCURRENTLY` so readers aren't blocked) for the expensive recurring aggregates.
4. If reporting genuinely needs different indexes, storage layout, or full history, stop trying to serve both from one system — CDC into a warehouse (Redshift/Snowflake) and let reporting have its own.

The judgement is knowing when to stop optimising and separate the workloads.
OLTP wants narrow indexed lookups; analytics wants wide scans and columnar
storage. Past a point they're incompatible on one engine and every further
optimisation trades one against the other.

---

**J6. What's your SLO and what happens when you breach it?**

p95 < 300ms and p99 < 800ms on reads, p95 < 500ms on writes, 99.9% availability
— baselined against the *current ORDS* latency so "no worse than today" is
measurable rather than asserted, since a stated goal of the migration was not
regressing.

Enforced in CI with k6 thresholds so a regression fails the build, and in
production with auto-rollback: error rate > 1% or 3× baseline, or p99 > 2×
baseline, over 5 minutes, reverts the routing table. Rollback is a config change
taking seconds, not a deploy — which is the property that made an aggressive
canary schedule defensible in the first place.

---

## K. Frontend

**K1. How did 22 VBCS fragments map to React?**

One feature folder each — components, hooks, API calls, types co-located.
Fragments were already self-contained units with their own variables and action
chains, so the boundary transferred cleanly. Rule: features never import from
each other; anything shared moves to `shared/`. Without that, 22 features become
one tangle — which is roughly what produced a 5,400-line fragment in the
original.

---

**K2. What's the most common mistake migrating a VBCS-style app to React?**

Treating server state as client state. Most VBCS "page variables" hold data
fetched from an endpoint — that's a cache, not application state. Rebuilding it
as `useState` + `useEffect` + manual refresh means hand-rolling caching,
deduplication, staleness, retries and loading flags, badly.

It's server state, so it belongs in TanStack Query, which provides all of that.
The manual `isLoading` variables in the VBCS chains map to `isPending`, not to
another `useState`.

---

**K3. How does the UI handle the 409 from a duplicate completion?**

As information, not an error. The backend now correctly returns 409 to the loser
of the race, and the user's intent — "this inspection should be complete" — has
in fact been satisfied. So: an informational toast ("already completed"),
invalidate the query so they see real state, and navigate where they were going.

A red error dialog would be technically accurate and wrong for the user. Plus
`disabled` while pending as cheap client-side protection — never the only
protection, since a flaky network, a second tab, or a determined user all bypass
it. The server guarantees are what hold.

---

## K2. Legacy code archaeology & remediation

*Questions arising from the second-pass findings ([doc 11](./11-deep-defect-analysis.md)).
These are the strongest material in the bank — they are specific, verifiable, and
show judgement under real constraints.*

**K2-1. You found a bug that had been "fixed" four times. How do you approach code with that history?**

The repeated-fix pattern is itself the diagnostic signal. When I saw v5.51 add
cleanup, v5.53 add a guard, v5.53a add exception handling *for the guard*, and
v5.54 add logging *for the cleanup*, that told me something specific: four
changes had accreted *around* a mechanism without anyone verifying the mechanism
itself. So I read the guard rather than the fixes.

The general habit: when a defect recurs, stop fixing the symptom and go
re-derive the invariant. Here the invariant was "exactly one request may
transition this inspection to complete," and nothing in the code actually
enforced it — the predicate was correct but its result was never inspected.

The second thing that history gave me was a *test*. Four failed fixes over 13
months meant the failure mode was well-documented in tickets even though it was
unreproducible on demand. That's enough to write a deterministic concurrency
test, which is what finally pinned it.

---

**K2-2. You found compensating deletes that destroy procurement data. Walk me through it and tell me what you did.**

*This is the highest-signal story in the set.*

Because the race created duplicate estimates, an earlier release had added code
to delete the surplus ones — cascading across five tables, including
`xxvps_po_distributions`, which holds purchase-order distributions. So
procurement records were being deleted to tidy up after a concurrency bug.

Two things made it worse. First, the two branches implement **opposite**
retention policies: with exactly two duplicates it deletes the *lowest*
`est_hdr_id`, keeping the newest; with three or more it deletes everything
*above* the lowest, keeping the oldest. Contradictory, so at least one branch is
wrong by definition, and both delete irreversibly. Second, the survivor is
chosen purely by id ordering — not by which estimate had lines, approvals, or an
actual purchase order against it. If a technician's twenty minutes of work
happened to lose the id comparison, it was deleted.

What I did, in order:

1. **Treated it as a production incident, not a migration task.** I queried the historical log lines that a later release had added (`'Deleting child records%'`) to enumerate which `est_hdr_id`s had actually been deleted, and reconciled those against purchase-order records to establish whether real procurement data had been lost. That question has to be answered before anything else, and it's answerable today.
2. **Fixed the root cause,** which made the cleanup unnecessary — with a correct compare-and-swap the second estimate cannot exist, so there is nothing to clean up.
3. **Deleted the cleanup code rather than porting it.** That's the part I'd emphasise: it's not a feature, it's scar tissue. Porting it would have carried a data-loss bug into the new system and made it permanent.

The lesson: compensating logic is a signal that an invariant isn't enforced
upstream. Before you port compensation, ask what it's compensating for — and
whether fixing that makes the compensation dead code.

---

**K2-3. You found a SQL injection vector. How did you handle disclosure and remediation?**

Carefully, because it was in a live system and the fix could not wait for the
migration.

HTTP query parameters (`stockNo`, `org`) were string-concatenated into PL/SQL
blocks that were then executed as `DBMS_SCHEDULER` jobs — three separate sites.
The jobs run asynchronously under the schema owner's privileges, outside the
request transaction, so injected code executes detached from any request-scoped
control and after the response has been returned. And there was **no input
validation anywhere** in the 7,200-line package — no `REGEXP_LIKE`, no
`DBMS_ASSERT`, no `VALIDATE_CONVERSION`.

The detail I'd point at: at one site, the *adjacent* interpolated value was
correctly escaped with `REPLACE(x,'''','''''')` in the very same expression,
while the HTTP-supplied value was not. So the idiom was known and inconsistently
applied — the same signature as the rowcount bug.

Handling it:

1. **Reported through the security channel first**, with the three locations, the data flow from HTTP parameter to execution, and the privilege context — not a working exploit. The finding is the missing escaping; you don't need a weaponised payload to justify fixing it.
2. **Stated exploitability honestly, including what I couldn't determine.** Stock numbers are numeric in practice, and I could not tell from the artifacts whether the ORDS layer constrained the parameter before it reached PL/SQL — the module definitions weren't in the export. That's the difference between "defence in depth is missing" and "there's a live path," and overstating it would have burned credibility.
3. **Short-term patch:** validate at both layers, and escape at all three sites to match what one site already did.
4. **Structural fix:** the pattern existed only because PL/SQL needed a way to defer work. The transactional outbox plus a Kafka consumer removes it — parameters travel as typed JSON fields and are never concatenated into executable text. **The vulnerability class is eliminated by the architecture rather than patched.**

That last point is the one worth making generally: when a security finding and an
architectural decision point the same way, the architecture argument gets much
stronger. It stopped being "Kafka is nicer" and became "Kafka removes an
injection class."

---

**K2-4. A "performance fix" turned out to be a hand-rolled materialized view. What was wrong with it?**

It ran `TRUNCATE` on two tables, then rebuilt them in a loop over
organizations. `TRUNCATE` is DDL, so it issues an **implicit commit** — meaning
the emptying is immediately visible to every other session. Any user loading the
inspection screen between the truncate and the end of the loop got missing or
partial operation groups, silently. And because the truncate had already
committed, a failure partway through left the tables permanently half-populated
with no rollback available.

There was also a latent `ORA-01722`: `ORDER BY TO_NUMBER(op_grp_code)` on a
column that's treated as text elsewhere in the same statement. It works until
the first alphanumeric operation group is created. The `ORDER BY` was pointless
anyway — ordering rows inside an `INSERT ... SELECT` confers nothing on read
order.

Target: an actual materialized view with `REFRESH MATERIALIZED VIEW
CONCURRENTLY`, which builds the new contents and swaps atomically without
blocking readers and without an intermediate empty state. It requires a unique
index, which is why that index isn't optional. Plus the Redis cache in front.

What I like about this one as a story: the endpoint had been performance-tuned
three separate times across two years. All three rounds were spent tuning SQL
over master data that changes monthly and is identical for every user in an
organization. Nobody had asked whether it needed recomputing at all. Two
declarative statements replaced all of it.

---

**K2-5. The API had the same identifier under four names in three locations. Does that actually matter, or is it just untidy?**

It matters, and specifically for three reasons beyond aesthetics.

**Business identifiers in headers break observability.** On 15 endpoints the
vehicle identifier was an HTTP header. That means the URL doesn't identify the
resource: access logs and traces don't show which vehicle a request touched,
requests aren't reproducible from a log line, HTTP caching can't key on it, and
a proxy can't route or shard on it. When I wanted to answer "what happened to
vehicle 2001873748," the data wasn't in the logs.

**A verb in a header destroys authorization granularity.** Ten endpoints
multiplexed several operations through one URL using an `action` header. You
cannot write per-operation authorization when the URL doesn't identify the
operation — so `@PreAuthorize` has to be coarse, and per-operation rate limits,
metrics and audit all require parsing the header.

**One endpoint declared the actor in two places at once.** `userName` appeared as
both a query parameter and a header on the same delete operation, with no
documented precedence. Whichever the binding reads, the other is silently
ignored — so the recorded actor on a destructive operation may not be the actual
actor.

Practically: I kept the legacy shapes behind an adapter during strangler-fig so
the existing client kept working, and exposed canonical resource-oriented paths
to the new client. That adapter layer was work I hadn't costed initially, and I'd
call that out as an estimation miss — I'd found it late, and it pushed the
foundation phase from 6–8 weeks to 8–10.

---

**K2-6. You said the OpenAPI export was stale. How do you migrate against an untrustworthy contract?**

You don't trust it — you observe the real one.

Nine endpoints declared no parameters at all, and one documented endpoint
required an `org` parameter in its PL/SQL that the spec didn't mention. Since the
React client was going to be *generated* from that spec, an inaccurate spec
would have produced a client that fails at runtime in ways typing can't catch.

Two things. First, verify each contract against the ORDS module definitions —
which, notably, weren't in the export I was given, so I flagged obtaining them
as an explicit deliverable rather than assuming. Second, and more usefully:
**capture real traffic during shadow mode and generate schemas from observed
requests and responses.** Shadow mode was already running both implementations
against production traffic for diffing, so the observed contract was a free
by-product. Traffic doesn't lie about what the contract is; an export from a
low-code tool sometimes does.

---

## N. Stack-specific deep dive

*Java 21 · Spring Boot 3 · Aurora PostgreSQL · MSK/Debezium · EKS · jOOQ · BFF.
These are the questions an interviewer who has actually **run** this stack asks —
where the chosen technology's specific behaviour, not general principle, decides
the answer.*

---

**N1. You said 10 connections per pod. Java 21 has virtual threads — does that change your answer?**

*Tests: whether you understand what Loom actually solves. The most likely
"gotcha" question on a 2026 Spring Boot stack.*

Not the way people usually expect, and it's worth being precise because the two
constraints get conflated.

Virtual threads remove the **thread** constraint. Under the old model, a request
blocked on a database call held a platform thread — an OS thread, ~1MB of stack —
so the Tomcat pool (200 threads) capped concurrency, and the fix was to avoid
blocking. With `spring.threads.virtual.enabled=true`, a blocked virtual thread
unmounts from its carrier and costs almost nothing. You can have 10,000 in-flight
requests.

But they do **not** remove the **connection** constraint. Postgres still forks a
backend process per connection, and the CPU still can only run so many
concurrently. The database is the scarce resource, and it was scarce for reasons
that have nothing to do with how the JVM schedules threads.

So the pool size stays roughly where it was. What changes is *where the queue
forms and what it costs*: previously, requests queued for a platform thread and
each waiting request consumed real memory. Now they queue for a connection, cheaply.
That's a genuine improvement in overload behaviour — the app degrades more
gracefully — but the throughput ceiling is unchanged, because it was always the
database.

The trap worth naming: virtual threads **pin** to their carrier thread inside
`synchronized` blocks. Some older JDBC drivers and connection pools synchronize
heavily, so a pinned virtual thread blocks a carrier thread and you get carrier
starvation — worse than the platform-thread pool you replaced. Modern pgJDBC and
HikariCP are fine, but it needs verifying with `-Djdk.tracePinnedThreads=full`
before enabling it in production, not assumed.

> This supersedes the connection-pool answer in **J2** where they appear to
> conflict: J2's sizing arithmetic is still correct, but the reason is
> "connections are scarce", not "threads are scarce."

---

**N2. Why not go reactive — WebFlux and R2DBC?**

Considered and rejected, for three reasons specific to this workload.

First, **virtual threads capture most of the benefit at a fraction of the cost.**
The main argument for reactive was thread efficiency under blocking I/O, and
Loom addresses that without asking the team to write everything in
`Mono`/`Flux`.

Second, **the ecosystem cost is real.** R2DBC has no mature JPA equivalent, jOOQ
support is workable but less well-trodden, and — critically — the debugging story
is much worse. Stack traces in reactive chains don't show you the logical call
path. For a team moving *from PL/SQL* to Java, that's a steep second learning
curve stacked on the first.

Third, **the workload isn't a good fit.** Reactive pays off for high-fan-out I/O
and streaming. This is a CRUD-and-workflow application with a few hundred
concurrent internal users where the bottleneck is database contention. Reactive
would move the bottleneck nowhere and make everything harder to read.

What I'd give up by not going reactive: genuine backpressure semantics, and
better efficiency if we later add a high-fan-out aggregation endpoint. If that
arrives, it can be one reactive service rather than a whole reactive codebase.

---

**N3. Aurora fails over mid-request. What happens?**

The writer is promoted from a replica, typically in 30–60 seconds (usually under
30 with the cluster endpoint). Concretely:

**In-flight transactions are lost.** Any open transaction on the old writer is
rolled back — there is no transparent continuation. Connections in the pool are
now pointing at an instance that is either gone or has become a reader, and
writes against it fail with a read-only error. HikariCP won't notice until it
tries to use them.

What we do about it:

- Connect via the **cluster endpoint**, not an instance endpoint, so DNS follows the promotion. Set a short JDBC `socketTimeout` — otherwise a connection to a vanished instance can hang far longer than the failover itself.
- Use the **AWS JDBC Driver for PostgreSQL**, which monitors cluster topology and fails over faster than DNS TTL allows. Worth the non-standard driver specifically for this.
- Configure HikariCP `validationTimeout` and a connection test so stale connections are evicted rather than handed out.
- **Idempotency keys make the client retry safe** — this is where §3.5 earns its cost outside the double-click case. A failover mid-`complete-inspection` means the client retries with the same key; if the transaction had committed before the failover, the stored response replays; if it hadn't, the work re-executes correctly.

The honest limitation: a 30-second write outage is visible to users regardless.
We don't try to hide it — the UI surfaces a retryable error rather than pretending.

---

**N4. Why Aurora rather than RDS Postgres, or self-managed?**

Aurora over RDS for the storage architecture: replicas share one distributed
storage volume rather than replaying WAL, so replica lag is typically
milliseconds instead of seconds, and adding a replica doesn't add write
amplification. Given the read/write splitting in §4.5 and the read-your-own-writes
problem in **J3**, low lag directly reduces how often the writer-pinning
mitigation fires. Failover is also faster.

What Aurora costs: more money, storage-based I/O billing that's harder to predict
than provisioned IOPS, and a proprietary storage layer — so "we could move to
self-managed Postgres" becomes a migration rather than a restore. Some extensions
aren't available, which is why doc 04 rules out `pg_background` for the
autonomous-transaction problem.

Self-managed on EC2 was rejected on operational cost: we would own patching,
backups, failover automation and replication for no functional gain, on a team
with one platform engineer.

---

**N5. A rolling deploy is in progress. What happens to in-flight HTTP requests and Kafka consumers?**

Two different problems that people usually only answer one of.

**HTTP:** Kubernetes sends `SIGTERM` and removes the pod from the Service
endpoints — but those are *concurrent*, so the kubelet may kill the pod while the
load balancer still routes to it. Fix: a `preStop` hook that sleeps ~5 seconds so
endpoint removal propagates before shutdown begins, plus Spring's
`server.shutdown=graceful` and a `spring.lifecycle.timeout-per-shutdown-phase`
that lets in-flight requests finish. `terminationGracePeriodSeconds` must exceed
the sum, or the kubelet `SIGKILL`s mid-request.

**Kafka:** this is the part that gets missed. A terminating consumer triggers a
**group rebalance**, and during a rolling deploy of N pods you get N rebalances.
Each one stops consumption for the whole group briefly, and any in-flight message
whose offset wasn't committed is redelivered to whoever picks up the partition —
which is precisely why consumers must be idempotent (§3.5), not merely as a
theoretical property but as a routine consequence of deploying.

Mitigations: `spring.kafka.listener.ack-mode: manual_immediate` so offsets commit
promptly rather than in batches; a shutdown that lets the current poll finish
before leaving the group; and **static group membership**
(`group.instance.id`) with a `session.timeout.ms` longer than the pod restart
window, so a restarting pod rejoins with its existing assignment instead of
triggering a full reassignment.

The trade-off with static membership: a genuinely dead pod isn't detected until
the session timeout expires, so failure recovery is slower. For a rolling deploy
that's the right trade; for a crash-looping pod it isn't.

---

**N6. Debezium's initial snapshot of a large table — what's the concern?**

The default snapshot mode reads the entire table to establish a baseline before
streaming changes. On a large table that means a long-running read transaction —
which on the Postgres side blocks vacuum from reclaiming dead tuples for its
duration (the long-transaction problem from **D6**), and on the Oracle source
holds a read-consistent view that pressures undo.

It's also all-or-nothing: a connector restart partway restarts the snapshot from
the beginning.

The answer is **incremental snapshots** (Debezium's signal-based
`execute-snapshot`), which chunk the table and interleave chunks with ongoing
streaming. Restartable, no single long transaction, and streaming isn't blocked
waiting for the backfill. For our largest tables that's the difference between a
maintenance window and a background task.

Related decision: we snapshot into the `landing` schema, not `carli`
(**ADR-004**), precisely so the snapshot isn't blocked by constraint violations
on legacy data — a constraint failure mid-snapshot stalls the connector and lag
grows unbounded.

---

**N7. The Debezium connector dies and the offsets are lost. Now what?**

Depends what "lost" means, and the distinction matters:

**Offsets lost but the replication slot survives:** the slot has retained WAL from
the last confirmed position, so restarting the connector resumes from there.
Some events are re-delivered — fine, consumers are idempotent.

**The replication slot was dropped:** unrecoverable by streaming, because Postgres
has since recycled that WAL. You need a fresh snapshot, or a bounded incremental
snapshot over the affected time range if you can establish one.

The failure to actually worry about is the opposite one: **an orphaned slot**. If
a connector stops but its slot remains, Postgres retains WAL indefinitely waiting
for a consumer that never returns — and fills the disk. That's a database outage
caused by a stopped connector, which is a genuinely surprising failure mode.

So: alarm on `pg_replication_slots.confirmed_flush_lsn` lag and on slot
inactivity, not just on connector health. Slot lag is the leading indicator; disk
full is the lagging one.

---

**N8. `SECURITY DEFINER` vs `SECURITY INVOKER` — and why does `SET search_path` matter?**

`INVOKER` (the default) runs with the caller's privileges; `DEFINER` runs with the
function owner's. `DEFINER` is how you grant narrow, controlled access to
something a caller can't touch directly.

The attack it enables: unqualified object names inside the function resolve
through the **caller's** `search_path`. So if a `DEFINER` function references
`inspection_header` unqualified, a caller who can create objects puts a
`inspection_header` in a schema earlier in their path, and the function operates
on the attacker's table **with the owner's privileges**.

Hence, on every function:

```sql
SECURITY INVOKER
SET search_path = carli, pg_temp
```

Pinning the path makes resolution independent of the caller. `pg_temp` goes
**last** — if it's first, a temporary table can shadow a real one, which is the
same attack by another route.

The policy in doc 04: `INVOKER` by default; `DEFINER` only with a stated reason
and always with a pinned `search_path`. Given this codebase's history with
unvalidated input (**D-11**), defaulting to the less privileged option is the
right posture.

---

**N9. Why is `fn_get_inspection_steps` marked `STABLE`, and when would that be wrong?**

Volatility tells the planner what it may assume:

- `IMMUTABLE` — same inputs always give the same result, forever. Can be constant-folded at plan time and used in an index expression.
- `STABLE` — constant within a single statement, but may change between statements. Can read the database.
- `VOLATILE` (the default) — may return anything, may have side effects. The planner must call it per row.

`STABLE` is correct for that function because it reads tables but writes nothing.
The practical payoff: the planner can evaluate it once for a scan rather than
per row, and it becomes eligible for parallel plans.

Getting it wrong in either direction has consequences. Marking something
`IMMUTABLE` that reads a table is the dangerous error — the result can be folded
into a cached plan or an index, and the index silently disagrees with the data.
Leaving something `VOLATILE` that isn't is merely slow: the planner calls it per
row and can't parallelise.

There's also a related detail from doc 04: writing the function in
`LANGUAGE sql` rather than `plpgsql` where the body is a single statement lets
the planner **inline** it, so it participates in the surrounding query's plan
instead of being an opaque call. That is often a larger win than the volatility
marking.

---

**N10. jOOQ generates code from the schema, and Flyway creates the schema. How does that work in CI?**

The chicken-and-egg is real: codegen needs a database, and the database is
defined by migrations that live in the same build.

The sequence: Testcontainers starts a Postgres, Flyway runs the migrations
against it, jOOQ generates from the resulting schema, then compilation proceeds.
Bound to the `generate-sources` phase so it happens before `compile`.

Two decisions worth stating.

**Generated code is not committed.** It's a build artifact; committing it invites
drift between the checked-in classes and the migrations. The cost is a slower
clean build, mitigated by container reuse and a build cache.

**This gives compile-time schema verification for free**, which is the real
argument for jOOQ over hand-written SQL. Drop a column in a migration and every
query referencing it fails to *compile* — you find it in CI rather than at
runtime. Against the ~40-table model here, with an ongoing migration renaming
things, that's worth the build complexity.

---

**N11. You use JPA and jOOQ in the same transaction. Do they see each other's writes?**

Only if you're careful, and this is a genuine trap.

Both must use the **same** `DataSource` and participate in the same Spring
transaction — jOOQ's `DSLContext` configured with a
`TransactionAwareDataSourceProxy`, or it will open its own connection, run in a
separate transaction, and not see the JPA writes at all.

Even then: **Hibernate defers writes until flush.** So a jOOQ query issued after
a JPA `save()` but before a flush executes against a database that hasn't seen
the insert. JPA flushes before its *own* queries, but it has no idea jOOQ exists.

Two options. Either call `entityManager.flush()` explicitly before the jOOQ read,
which works but couples the layers in an easy-to-forget way. Or — what we do —
**don't mix them within a single use case.** Writes go through JPA, complex reads
go through jOOQ, and a use case doesn't jOOQ-read something it just JPA-wrote.
Where a read-after-write really is needed, it reads from the in-memory aggregate,
which is authoritative anyway.

That's the practical answer to "why have a rule about which tool goes where" —
it's not tidiness, it's avoiding this exact class of bug.

---

**N12. Where does the BFF keep sessions, and what breaks with multiple pods?**

In Redis — a **separate instance** from the cache cluster, for the reason in
§6.4: the cache runs `allkeys-lru`, and evicting a session under memory pressure
logs a user out at random. Session state isn't reconstructible, so it doesn't
belong in an eviction-policy cache.

Spring Session handles the plumbing. The alternative — sticky sessions at the load
balancer — was rejected: it survives neither a rolling deploy nor a pod eviction,
and it makes scaling uneven.

The subtle failure is the **refresh race.** Two concurrent requests both find the
access token expired and both try to refresh. With Okta's refresh-token rotation,
the first refresh invalidates the token the second is using, so the second fails
and the user is logged out — intermittently, under concurrency, which makes it
miserable to reproduce.

Fix: a short-lived distributed lock around refresh, keyed by session. The loser
waits and re-reads the refreshed token rather than refreshing again. This is a
legitimate use of a Redis lock under the **B6** rule — a rare double-refresh is
a recoverable annoyance, not a correctness violation.

---

**N13. Does the React UI do optimistic updates? What happens on a 412?**

Selectively, and the 412 case is exactly why.

For low-stakes, high-frequency edits — toggling an inspection step result —
optimistic updates are worth it: the UI feels immediate and the failure is cheap
to undo. TanStack Query's `onMutate` snapshots the cache, applies the change, and
`onError` rolls back to the snapshot.

But a 412 means *someone else changed this record*, so rolling back to the
client's snapshot is wrong — that snapshot is stale too. The correct response is
to discard local state entirely and refetch:

```ts
onError: (err, _vars, ctx) => {
  if (err.status === 412) {
    qc.invalidateQueries({ queryKey: key });     // refetch, don't restore
    toast.warn('Updated by someone else. Reloaded.');
  } else {
    qc.setQueryData(key, ctx.previous);          // ordinary rollback
  }
}
```

And **no optimistic updates on `complete-inspection` or estimate approval.** Those
create financial records and the server may legitimately answer 409 (someone else
completed it). Showing a success the server hasn't confirmed, on an operation
that commits money, is the wrong default — those endpoints show a pending state
and wait.

Knowing where to stop applying a technique is more of the answer here than
knowing how to apply it.

---

## L. Behavioural & judgement

**L1. Tell me about the hardest bug you've debugged.**

*The set-piece. Structure: symptom → investigation → root cause → fix → systemic change.*

Inspection completion occasionally created two estimates for one vehicle.
Intermittent, unreproducible on demand, and it had been "fixed" four times over
13 months.

Reading the history was the clue — v5.51 added cleanup logic, v5.53 added a
guard, v5.53a added exception handling for the guard, v5.54 added logging for the
cleanup. Four changes, all *around* the guard, none *to* it. That pattern says
nobody had confirmed the guard worked.

The guard was a compare-and-swap: update a flag from `'N'` to `'I'`, proceed only
if you won. The predicate was correct. But the code branched on
`cursor%FOUND` — whether the header existed — instead of `SQL%ROWCOUNT` —
whether the update matched. Both racers found the header, both proceeded. The
duplicate-detection branch could only fire when no header existed at all, which
is a different condition entirely.

Confirmed with a concurrency test: 20 threads on a barrier, released together,
asserting exactly one estimate. It failed against the ported logic and passed
against a rowcount check.

Two further problems fell out. The commit happened before the work finished, so
a session death stranded the flag and permanently blocked that vehicle — fixed
with a 5-minute lease making the claim reclaimable. And the exception handler
reset the flag if its local success variable was set, but that variable was true
for *both* racers, so a losing request that errored would release the winner's
claim mid-flight — a lock-stealing bug layered on the original.

The systemic changes mattered more than the fix: that concurrency test is now
the template for every state transition; we alarm on the *business symptom*
(duplicate estimates > 0) rather than the mechanism, so a regression surfaces
regardless of cause; and the review checklist now asks explicitly whether any
conditional update's affected-row count is checked.

The lesson I took: an unchecked return value on a conditional update is
indistinguishable from a working guard until it's under load. It's not a
concurrency bug so much as an error-handling bug in concurrency's clothing —
and four smart engineers missed it because each assumed the previous fix had
addressed the guard itself.

---

**L2. Tell me about a time you disagreed with a technical decision.**

*Have a real one. The structure: position, their reasoning, how you resolved it, and — importantly — a case where you were wrong.*

Template from this work: the initial instinct was to port PL/SQL to PL/pgSQL
one-to-one, which is defensible — fastest path, preserves the latency profile,
uses the team's deepest skill. My concern was that it carries forward
untestability, and we had concrete evidence of what that costs: a race condition
that survived four fixes precisely because nobody could write a test for it.

Rather than argue in the abstract, I proposed the placement rule — database only
for demonstrably set-based work with a measured ≥30% benefit — and offered
pgTAP-in-CI so the functions that *did* stay were tested. That reframed it from
"Java vs PL/SQL" to "what's the testable subset," which was a question we could
answer with data instead of preference.

Worth pairing with a genuine case where you were overruled and it worked out, or
where you were simply wrong. Interviewers discount disagreement stories where
the candidate is always right.

---

**L3. What would you do differently?**

Three honest ones:

**Validate the CDC path in week one.** Whether LogMiner-based Debezium is
permitted on Oracle ATP is a binary fact that gates the entire sync strategy,
and it's discoverable in a day. Building the plan first and validating the
assumption later is backwards — that's the largest schedule risk in the whole
migration.

**Write the concurrency test before the port, not during.** The 20-thread test
is the clearest statement of what the migration is *for*. Having it first would
have framed every design conversation around a failing test rather than an
argument.

**Push harder on characterisation tests earlier.** We leaned on shadow-diffing
production traffic, which is powerful but slow — you wait for real traffic to
exercise a path. Some of that could have been front-loaded by replaying captured
production requests against both implementations in CI.

---

## M. Questions to ask them

Signals seniority as much as your answers do:

**On engineering practice**
- How do schema changes reach production today — who runs them, and what's the rollback?
- What's your p99 on the busiest endpoint, and who gets paged when it regresses?
- Is there a service you're afraid to deploy on a Friday? What makes it that way?

**On the specific problem**
- When a bug reaches production, what does the post-mortem change — code, process, or nothing?
- How much of the business logic exists only in someone's head?
- What's the oldest piece of code still in the critical path, and who understands it?

**On the role**
- What does the first 90 days look like, concretely?
- Is this role expected to migrate a system, or own it afterwards? (Different jobs — the second is harder and rarer.)
- What's the split between new work and keeping existing systems alive?

**The one that gets the most honest answer**
- What's the thing about working here you'd want to know if you were me, that doesn't come up in interviews?

---

## Appendix — the 60-second architecture summary

Rehearse this. It's the answer to "walk me through the system," and you will be
asked it first.

> Vehicle reconditioning workflow — inspection, estimate, approval, build, QC —
> across multiple sites. It was an Oracle VBCS front end talking to ORDS, which
> was a thin declarative wrapper over PL/SQL. All the business logic lived in the
> database; 7,000 lines in the inspection package alone.
>
> We migrated to React, Spring Boot and Postgres on EKS, using a strangler fig
> behind a routing facade — 83 endpoints moved incrementally, with CDC keeping
> the two databases in sync so rollback was a routing change rather than a data
> recovery. That mattered because five years of undocumented business rules
> meant we had to validate by diffing both implementations against real traffic.
>
> Logic mostly moved to Java for testability, but we kept a handful of PL/pgSQL
> functions where the work was genuinely set-based, tested with pgTAP in CI and
> deployed through Flyway repeatable migrations.
>
> The interesting part was concurrency. There was a race in inspection
> completion that had been patched four times over a year — a compare-and-swap
> that checked whether a cursor found a row instead of whether the update won,
> so both racers proceeded and created duplicate estimates. Fixing it properly
> meant a real CAS with a rowcount check, a lease for crash recovery, an
> idempotency-key layer for client retries, and a transactional outbox so the
> downstream effects couldn't diverge from the committed state.
>
> Okta replaced an unauthenticated `userName` HTTP header, migrated in shadow
> mode first so we could find every forgotten caller before enforcing.

---

**Back to:** [README](./README.md)
