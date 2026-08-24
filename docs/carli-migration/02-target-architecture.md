# 02 — Target Architecture & Decision Log

> **How to use this document in an interview.** Nobody asks "what steps did you
> run?". They ask *"why did you choose that, and what did it cost you?"* Every
> section below is written as a decision record: options considered, the choice,
> the reasoning, and — most importantly — **what we gave up**. A decision with no
> stated downside is a decision you haven't actually thought through, and a
> senior interviewer will probe exactly there.

---

## 2.1 Target topology (AWS)

```
                    ┌────────────────────────────────────────────────┐
   Browser          │  CloudFront + S3   (React SPA, static)         │
   (React SPA) ────►│  Okta-hosted login (Auth Code + PKCE)          │
                    └───────────────────┬────────────────────────────┘
                                        │ Bearer JWT (RS256)
                                        ▼
                    ┌────────────────────────────────────────────────┐
                    │  ALB  →  EKS Ingress (nginx)                   │
                    │  WAF, TLS termination, rate limit              │
                    └───────────────────┬────────────────────────────┘
                                        ▼
       ┌────────────────────────────────────────────────────────────────┐
       │  EKS: carli-recon-api  (Spring Boot 3.x, Java 21)              │
       │  ┌──────────────────────────────────────────────────────────┐  │
       │  │ Filter chain: TraceId → JWT auth → RateLimit → Idempotency│  │
       │  ├──────────────────────────────────────────────────────────┤  │
       │  │ api  →  application (@Transactional)  →  domain           │  │
       │  │                        │                                  │  │
       │  │              ┌─────────┴─────────┐                        │  │
       │  │              ▼                   ▼                        │  │
       │  │       persistence           outbox (same tx)              │  │
       │  │     JPA │ jOOQ │ PL/pgSQL                                 │  │
       │  └──────────────────────────────────────────────────────────┘  │
       └────┬───────────────┬──────────────────┬────────────────────────┘
            │               │                  │
            ▼               ▼                  ▼
   ┌─────────────────┐ ┌──────────┐   ┌──────────────────┐
   │ Aurora Postgres │ │ElastiCache│   │ MSK (Kafka)      │
   │ writer + 2 RR   │ │  Redis    │   │ via Debezium     │
   │ PgBouncer       │ │  L2 cache │   │ outbox connector │
   └─────────────────┘ └──────────┘   └────────┬─────────┘
                                                │
                        ┌───────────────────────┴──────────────────┐
                        ▼                                          ▼
              ┌───────────────────┐                    ┌──────────────────────┐
              │ notification-svc  │                    │ integration-svc      │
              │ → SES (email)     │                    │ → LARS, GCP pricing  │
              │ idempotent consumer│                   │ Resilience4j CB      │
              └───────────────────┘                    └──────────────────────┘
```

---

## ADR-001 — Where business logic lives

**Context.** ~7,200 lines in one inspection package alone, plus
`xxvps_est_dtls_pkg`, `xxvps_audit_eligibility_pkg`, `xxvps_lars_intg_pkg`,
`xxvps_ui_attach_comments_pkg`. The single biggest question of the migration.

**Options considered**

| Option | Pros | Cons |
|---|---|---|
| **A. Port PL/SQL → PL/pgSQL 1:1** | Fastest mechanical path; preserves latency profile; team's existing expertise applies directly | Carries forward D-1…D-6 verbatim; still untestable in CI; still deployed by DDL not by artifact; no type safety; no refactoring tools; hiring pool shrinks |
| **B. All logic in Java, DB is a dumb store** | Maximum testability, debuggability, portability; standard tooling; large hiring pool | Loses set-based efficiency on the inspection detail tree; N+1 risk; chatty round-trips for bulk operations; big-bang rewrite of the riskiest logic |
| **C. Hybrid — Java-first, PL/pgSQL only for genuinely set-based hot paths** ✅ | Testable orchestration; keeps set-based wins where they're measurable; incremental | Two languages; requires a **written rule** for what goes where, or it degenerates into "wherever the author felt like" |

**Decision: C — Hybrid, with an explicit placement rule.**

**The placement rule** (this is what makes C defensible rather than wishy-washy):

> Logic goes in PL/pgSQL **only if** it satisfies all three:
> 1. It is set-based over >1,000 rows *or* would otherwise require >3 DB round trips in a loop, **and**
> 2. It has no external I/O and no branching on non-database state, **and**
> 3. It has a measured latency benefit ≥30% versus the Java implementation, demonstrated on production-shaped data.
>
> Everything else goes in Java. When in doubt, Java.

**Applied to this system:**

| Workload | Placement | Why |
|---|---|---|
| Inspection/estimate workflow, status transitions, validation | **Java** `@Transactional` service | Branches on user role, external config, and time; needs unit tests; this is where D-1 lived |
| `GET_INSP_STEPS_MASTER` bulk read (D-7) | **PL/pgSQL `SETOF` function** + Redis | Pure set-based read over master data; 3 prior perf fixes prove the round-trip cost is real |
| Inspection detail tree fetch (hdr → details → ops → parts) | **jOOQ** single query + mapper | Avoids N+1 without hiding SQL; the join shape is complex and worth reading explicitly |
| Simple CRUD (lookups, user prefs, comments) | **Spring Data JPA** | Boilerplate elimination; no performance concern |
| Reporting/CSV extracts (`xx_email_sublet_ops`) | **jOOQ** + streaming | Large result set; needs `Stream` + cursor, not entity hydration |
| External calls (LARS, GCP pricing) | **Java** WebClient + Resilience4j, outside tx | D-3 — never from the DB |

**What we gave up.** Two languages to maintain and two skill sets on the team.
PL/pgSQL functions still can't be unit-tested as cheaply as Java. We accept
this for a deliberately small surface (target: <10 functions, <500 lines total),
and we test them with pgTAP under Testcontainers (§8.3) so they are at least
covered in CI — which they are not today.

**Why not ORM-only (B)?** Concretely: fetching one vehicle's inspection is
header → ~40 detail steps → ~3 operations each → ~2 parts each. Naive JPA
lazy-loading is 1 + 40 + 120 + 240 ≈ **400 queries**. At 1ms RTT that's 400ms of
pure network. The current PL/SQL does it in one round trip. Any argument for
"just use Hibernate everywhere" has to answer that number.

### On Hibernate specifically (you asked directly)

Use **all three**, chosen per access pattern — and be able to defend it:

- **Spring Data JPA / Hibernate** — writes to aggregates, simple CRUD.
  Gives you `@Version` optimistic locking (which is how we implement the
  existing `If-Match` contract), dirty checking, and cascade persistence.
  *Turn off* `open-in-view` (`spring.jpa.open-in-view=false`) — it is on by
  default and is a top source of production N+1 and connection-hold problems.
- **jOOQ** — complex reads, reporting, anything with window functions or
  recursive CTEs. Type-safe SQL, compile-time verified against the schema,
  no fighting the ORM. The `RANK() OVER (...)` in `xx_email_sublet_ops`
  translates directly.
- **Plain `JdbcTemplate`/`SimpleJdbcCall`** — invoking PL/pgSQL functions.

**The rule of thumb to state in an interview:** *ORM for writing object graphs,
SQL for reading result sets.* Most ORM pain comes from using it for the second.

---

## ADR-002 — Migration sequencing

**Options considered**

| Option | Risk profile | Rollback | Duration |
|---|---|---|---|
| **A. Big bang** | One catastrophic event; all 83 endpoints must be right simultaneously | Restore from backup; hours of downtime; data written to Postgres in the interim is lost | Shortest calendar time, highest variance |
| **B. Module-by-module vertical slices** | Clean domain boundaries | Per-module | Cross-module joins span two databases mid-flight — e.g. Estimate reads inspection details |
| **C. Strangler fig, endpoint by endpoint** ✅ | Failure blast radius = 1 endpoint | Flip one route back | Longest calendar time; requires sync layer |

**Decision: C — Strangler fig behind a routing facade.**

**Why, precisely.** The deciding factor is not general preference for
incrementalism — it is R1 from the risk register: *we do not know all the
business rules*. 90 changelog entries over 5 years encode rules nobody has
written down. The only safe way to discover them is to run both
implementations against real traffic and compare. That is impossible under (A)
and awkward under (B) because a vertical slice still cuts through shared tables.

**Mechanism.**

```
          ┌──────────────────────────────────────────┐
  React ─►│  Routing facade (nginx/ALB rules or a    │
          │  thin Spring Cloud Gateway)               │
          │  route table in config, per-endpoint      │
          └──────┬─────────────────────────┬──────────┘
                 │ migrated                │ not yet
                 ▼                         ▼
         Spring Boot API              Existing ORDS
                 │                         │
                 ▼                         ▼
         Aurora Postgres  ◄──CDC──   Oracle ATP
```

**Sequencing (dependency order, safest first):**

| Phase | Endpoints | Why this order | Exit criteria |
|---|---|---|---|
| **0** | none — build routing facade, CDC, observability, Okta shadow mode | Infrastructure must exist before any traffic moves | Facade passes 100% traffic through to ORDS with <5ms added latency |
| **1** | Master data & lookups (~12): `/master-data/*`, `/commonutils/lookUpValues`, `/commonutils/common-resource` | Read-only, cacheable, no writes to reconcile. Proves the whole stack end-to-end at near-zero risk. Immediately pays off D-7. | 7 days at 100% traffic, zero diff in shadow compare, p99 improved |
| **2** | Inspection **reads**: `/inspection/inspectionSteps`, `/inspection/getOpsByInspStep`, `/inspection/carinspectdata`, `GET /inspection/insp-dtls` | Exercises the complex read model (jOOQ tree fetch) with no write risk | Shadow-compare byte-identical for 7 days |
| **3** | Inspection **writes**: `start-inspection`, `POST insp-dtls`, `bt-actuals`, **`complete-inspection` last** | Highest risk. `complete-inspection` is D-1 — it goes last, alone, with the most soak time. | Concurrency test suite green; 14-day soak; zero duplicate estimates |
| **4** | Estimate + approval: `/est/*`, `/estapprove/*` | Depends on inspection being settled | As above |
| **5** | Issues, comments, attachments, panels, parts | Lower business criticality | — |
| **6** | Decommission ORDS modules; Oracle → read-only archive | — | 30 days no traffic |

**What we gave up.** A dual-write/CDC period of ~6–9 months where two systems
hold the same data, with reconciliation cost and cognitive load. Engineers must
reason about "which system owns this row right now". We mitigate with a single
explicit **ownership table** in config — every table has exactly one writer at
any time, and it is never ambiguous.

**The question you will be asked:** *"How do you handle an endpoint that writes
to a table another, not-yet-migrated endpoint reads?"* Answer: that is why the
phase order follows the **write-ownership graph**, not the URL structure. A
table's writer must migrate as an atomic group. `xxvps_insp_details` is written
by `POST insp-dtls`, `complete-inspection`, and `bt-actuals` — so all three move
together in phase 3, even though that makes phase 3 the biggest. Splitting them
would mean two systems writing one table, which CDC cannot reconcile safely
(conflicting writes have no deterministic resolution).

---

## ADR-003 — Data migration & sync strategy

> You pushed back here, and correctly: the interview question is not "what did
> you run" but "what was the best approach **and why, knowing the trade-offs**."
> So this ADR is written as the argument, not the runbook.

**The forcing constraint.** ADR-002 chose strangler fig. That choice *implies*
a period where both databases hold live data. So the real question is not
"how do we copy data once" but **"how do we keep two databases consistent for
six months, and how do we make that period safely reversible?"**

**Options considered**

| Option | How it works | Fails when… |
|---|---|---|
| **A. Dual-write from the application** | New code writes to both Oracle and Postgres | Non-atomic across two systems. A crash between writes leaves permanent divergence with no way to detect which is right. Requires 2PC/XA to be correct, which is operationally toxic and doesn't work across ORDS anyway. **Rejected on correctness.** |
| **B. Weekend cutover, bulk export/import** | Freeze, dump, load, validate, switch | Contradicts ADR-002 — there is no "the" cutover under strangler fig. Also: a 24-hour freeze on a system that gates vehicle throughput has direct revenue cost. |
| **C. Active data only, Oracle stays for history** | Migrate open vehicles; historical lookups hit Oracle | Cheapest and fastest, but permanently bifurcates reporting. Every future analytics question needs two sources. Defers cost rather than removing it. |
| **D. CDC (Debezium/GoldenGate), Oracle→Postgres, continuous** ✅ | Log-based capture streams committed Oracle changes into Postgres; backfill history; lag→0 then flip per endpoint | Requires supplemental logging on Oracle ATP; schema-drift discipline; ~2 weeks of setup |

**Decision: D — log-based CDC, with per-endpoint flip.**

**Why it wins, stated as trade-offs:**

1. **Correctness over convenience.** (A) is the only option that can produce
   silent, undetectable divergence. Log-based CDC reads the *committed*
   redo/WAL stream — it inherits the source database's own atomicity guarantee
   rather than trying to reconstruct one. That is the single strongest argument
   and the one to lead with.
2. **It makes the strangler fig reversible.** Because Postgres is continuously
   caught up, flipping an endpoint back to ORDS is a routing change, not a data
   recovery. Reversibility is the whole point of ADR-002; (B) and (C) weaken it.
3. **It gives us the shadow-compare harness for free.** With both stores live
   and consistent, we can run the new endpoint in shadow mode and diff its
   output against ORDS on real traffic — which is our only real mitigation for
   R1 (undocumented business rules).
4. **Cost is front-loaded and bounded.** ~2 weeks of setup, then it runs. (C)'s
   cost is unbounded because it never ends.

**What we gave up, explicitly:**

- **Operational complexity.** Debezium + Kafka Connect is real infrastructure
  with its own failure modes (connector death, offset loss, snapshot restarts).
  We accept it partly because we need Kafka anyway (ADR-005), so the marginal
  cost is a connector, not a platform.
- **Schema coupling during transition.** Postgres tables must stay
  CDC-compatible with Oracle's shape while we'd rather be redesigning them. We
  resolve this with **two schemas**: `landing` (Oracle-shaped, CDC target) and
  `carli` (redesigned, the real model), with transformation between them. This
  is the key design move — it decouples "keep in sync" from "design it properly"
  and lets us fix `''`≠NULL, timezone, and datatype issues in the transform
  rather than being frozen by CDC.
- **Direction is one-way.** Once an endpoint's writes move to Postgres, that
  table needs reverse-CDC (Postgres→Oracle) if any non-migrated ORDS endpoint
  still reads it. We minimise this by the write-ownership grouping in ADR-002
  and accept reverse CDC on a small number of tables during phases 3–4.

**The honest caveat to volunteer in an interview:** CDC is the right answer
*because we chose strangler fig*. If the constraint had been "small system,
2-week freeze acceptable, all rules documented", (B) would be the better
engineering choice and CDC would be over-engineering. The skill is matching the
sync strategy to the cutover strategy — they are not independent decisions.

---

## ADR-004 — Postgres schema design

**Decision: two-schema model.**

```
landing.*   — Oracle-shaped, CDC write target, no constraints beyond PK
              (a CDC target with strict constraints will stall the connector
               on any source data that violates them — and legacy data will)
carli.*     — the real model: proper types, constraints, TIMESTAMPTZ,
              natural naming; populated by transform from landing during
              transition, then becomes the sole store
```

**Key type mappings and the traps:**

| Oracle | Postgres | Trap |
|---|---|---|
| `VARCHAR2(n)` | `varchar(n)` / `text` | **`''` = `NULL` in Oracle, `''` ≠ `NULL` in Postgres.** The `NVL(col,'N')='N'` idiom appears throughout this codebase. A column that was `''` in Oracle becomes `NULL` on arrival — `COALESCE('' ,'N')` returns `''`, not `'N'`. **This will silently change branching.** Mitigation: transform normalises `''`→`NULL` explicitly, and a differential test asserts it. |
| `NUMBER` (no precision) | `numeric` / `bigint` / `int` | `NUMBER` is arbitrary precision. Blind `numeric` is slow; wrong `int` overflows. Profile actual value ranges per column before choosing. |
| `DATE` | `timestamptz` | Oracle `DATE` has seconds, no TZ. Store UTC; render per-org IANA zone (fixes D-8). |
| `CLOB`/`BLOB` | `text` / `bytea` | Large payloads → S3 with a key in the row, not inline (removes D-6). |
| `SYS_REFCURSOR` out-param | `SETOF record` / `refcursor` | Used in `process_insp_details`. Prefer returning `SETOF` a composite type. |
| Sequence `.nextval` | `GENERATED BY DEFAULT AS IDENTITY` | `BY DEFAULT` not `ALWAYS`, so migration can insert explicit legacy IDs. |
| `DECODE` / `NVL` | `CASE` / `COALESCE` | Mechanical, but `DECODE` treats `NULL=NULL` as true; `CASE` does not. Real behaviour change. |
| `ROWNUM` | `LIMIT` | `ROWNUM` applies before `ORDER BY` — a classic source of wrong "top N" results that may be *baked into current behaviour*. |
| Autonomous tx (logging) | *no equivalent* | D-9 — move logging to the app tier. |
| Unquoted identifiers | folds **lower**, Oracle folds **upper** | Never quote identifiers; use `snake_case` everywhere. |

**Indexing.** Driven by the observed access patterns — everything is keyed by
`(organization_id, stock_number)`:

```sql
-- the universal access path
CREATE INDEX ix_insp_hdr_org_stock ON carli.inspection_header (organization_id, stock_number);
-- partial index for the CAS hot path (only rows eligible to transition)
CREATE INDEX ix_insp_hdr_completable ON carli.inspection_header (inspection_hdr_id)
  WHERE completion_state = 'NOT_STARTED';
-- the detail tree fetch
CREATE INDEX ix_insp_details_hdr ON carli.inspection_detail (inspection_hdr_id)
  INCLUDE (inspection_step_id, inspec_result);
```

**Partitioning.** `inspection_detail`, `estimate_op_detail` and the audit/log
tables grow unboundedly. Partition by `RANGE (created_at)` monthly, with
`pg_partman` for rolling creation and detach-to-archive after 24 months. Do this
**at migration time** — retrofitting partitioning onto a large live table is
painful.

---

## ADR-005 — Async & eventing

**Decision: transactional outbox → Debezium → MSK → idempotent consumers.**

**The problem it solves.** D-3: today, `complete_inspection` makes an HTTP call
to LARS inside the transaction. The naive fix — "publish to Kafka instead of
calling HTTP" — has exactly the same bug: you cannot atomically commit a
database transaction *and* publish to a broker. If the publish succeeds and the
commit fails, you've announced an event that never happened. If the commit
succeeds and the publish fails, downstream never learns. This is the dual-write
problem again, and it is the single most important thing to be able to explain.

**The outbox pattern:**

```
BEGIN;
  UPDATE inspection_header SET completion_state='COMPLETED' WHERE ... AND completion_state='IN_PROGRESS';
  INSERT INTO estimate_header (...) VALUES (...);
  INSERT INTO outbox (aggregate_type, aggregate_id, event_type, payload)
       VALUES ('Inspection', :hdrId, 'InspectionCompleted', :json);
COMMIT;                       -- one atomic unit. Event and state commit together.
```

Debezium tails the Postgres WAL, sees the `outbox` insert, and publishes to
Kafka. The event is published **if and only if** the transaction committed.
Delivery is at-least-once, so consumers must be idempotent (§3.5).

**Topics and keys:**

| Topic | Key | Consumers | Why this key |
|---|---|---|---|
| `carli.inspection.events.v1` | `org:stockNumber` | notification, integration, analytics | Kafka guarantees ordering **within a partition**. Keying by vehicle means all events for one vehicle are ordered — which is what the domain requires. Keying by anything else (e.g. random) would let "completed" overtake "started". |
| `carli.estimate.events.v1` | `org:stockNumber` | notification, LARS integration | same |
| `carli.notification.commands.v1` | `recipientId` | notification-svc | fan-out per recipient; ordering per person |
| `carli.*.dlq.v1` | original key | alerting + manual replay | — |

**Email use case (your example).** `xx_email_sublet_ops` today is a nightly
PL/SQL procedure that builds a CSV in a `CLOB` and calls
`xxvs_cmn_utl_pkg.send_email`. Target:

```
Scheduled job (K8s CronJob, ShedLock-guarded so only one pod runs it)
   → jOOQ streaming query (no CLOB assembly, no 32k limits)
   → write CSV to S3
   → publish NotificationCommand{template: SUBLET_DAILY, s3Key, recipients}
   → notification-svc consumes → SES → records delivery in notification_log
```

Why better: the report generation and the sending are decoupled, so an SES
outage retries the send without re-running the query; the CSV is durable in S3;
delivery is observable; and a failed send goes to a DLQ instead of vanishing
into a `WHEN OTHERS` handler.

**What we gave up.** Eventual consistency. The estimate is created
transactionally, but the *email about it* may lag by seconds. That is correct
for notifications and would be wrong for, say, the estimate total shown on the
next screen — so anything the user must see immediately stays in the
transaction, and only genuinely asynchronous effects go through the outbox.
Being able to draw that line is the point.

---

## ADR-006 — Identity: Okta

**Decision: OIDC Authorization Code + PKCE for the SPA; JWT resource-server
validation in Spring; Okta groups → Spring authorities.**

**The security defect this fixes.** Today `userName` is an HTTP header
(§1.2). Anyone who can reach the ORDS endpoint can set it to any value and act
as that user, and the value is what lands in `CREATED_BY`. There is no
authentication binding at all. Post-migration, identity comes from a
cryptographically signed JWT and the header is ignored.

**Options considered for the SPA token flow:**

| Option | Verdict |
|---|---|
| Implicit flow | **Rejected.** Deprecated in OAuth 2.1; token in URL fragment, leaks via history/referrer. |
| Auth Code + PKCE, token in `localStorage` | Workable, widely used, but any XSS is a total token compromise. |
| Auth Code + PKCE, access token in memory + refresh in `httpOnly` cookie (BFF) ✅ | Token unreachable from JS; refresh survives reload. Costs an extra hop and a small stateful component. |

**Decision: BFF pattern** — chosen because this application authorises
**financial approvals** (`Approver`, `CentralApprover`, `Kick_Approver` roles
approve estimate spend). The impact of token theft is direct monetary loss, so
the extra hop is cheap insurance. For a read-only app I would have accepted
in-memory tokens and said so.

Role mapping (the 7 VBCS roles become Okta groups):

| VBCS role | Okta group | Authority |
|---|---|---|
| `Associate` | `carli-associate` | `ROLE_ASSOCIATE` |
| `Manager` | `carli-manager` | `ROLE_MANAGER` |
| `Approver` | `carli-approver` | `ROLE_APPROVER` |
| `CentralApprover` | `carli-central-approver` | `ROLE_CENTRAL_APPROVER` |
| `Kick_Approver` | `carli-kick-approver` | `ROLE_KICK_APPROVER` |
| `Super_User` | `carli-super-user` | `ROLE_SUPER_USER` |
| `Supplier` | `carli-supplier` | `ROLE_SUPPLIER` |

Full flow, token validation steps, and the approval-limit authorisation model
are in [05 — Security](./05-security-okta.md).

---

## ADR-007 — Caching

**Decision: two-level cache — Caffeine (L1, in-process) + Redis (L2, shared),
cache-aside, with event-driven invalidation.**

**What we cache** (and the reasoning, which is the actual interview answer):

| Data | Cache | TTL | Invalidation | Why |
|---|---|---|---|---|
| Inspection step master (D-7) | L1+L2 | 1h | Kafka `MasterDataChanged` | Changes ~monthly, read on every inspection load, 3 prior perf fixes |
| Lookup values, work areas, operations, resources | L1+L2 | 1h | event | Same profile |
| Okta JWKS | L1 | 24h | on `kid` miss | Avoids an Okta round-trip per request |
| User → roles/org | L2 | 5m | on logout | Small, hot, tolerable staleness |
| **Per-vehicle inspection state** | **never** | — | — | **Correctness.** This is the data D-1 races on. Caching it would reintroduce exactly the class of bug we're fixing. |
| Estimate totals / approval state | **never** | — | — | Financial data; must be read-your-own-writes |

**The line to be able to draw:** cache *reference data* (slow-changing,
shared, non-authoritative for decisions); never cache *transactional state
that a write decision depends on*. Stating this rule — and pointing at
`INSPECTION_COMPLETE_FLAG` as the example of the second — is a much better
answer than listing Redis features.

**Redis failure mode.** The cache is strictly an optimisation. If Redis is
unreachable, the app must serve from the database with degraded latency, not
fail. Implemented as a `CacheErrorHandler` that logs + increments a metric and
returns a miss, plus a Resilience4j circuit breaker so we stop calling a dead
Redis on every request.

Details, stampede handling and key design in [06 — Caching, Kafka & Async](./06-caching-kafka-async.md).

---

## ADR-008 — Schema migrations

**Decision: Flyway, run as a dedicated Kubernetes `Job` before rollout — not on
application startup.**

**Why not `spring.flyway.enabled=true` on boot?** With N replicas rolling, all
N attempt to migrate. Flyway's advisory lock makes that *safe* (only one wins)
but not *good*: the losers block on the lock during startup, readiness probes
time out, and a long migration can cascade into a failed deploy. Worse, a
rollback of the app doesn't roll back the schema. A separate job makes schema
change an explicit, observable, gated step.

**Repeatable migrations for PL/pgSQL.** This is the neat part of ADR-001's
hybrid choice: versioned migrations (`V__`) for tables, **repeatable**
migrations (`R__`) for functions/views. `R__` re-runs whenever its checksum
changes, so a PL/pgSQL function is edited in place in git like normal source
code and redeploys automatically — which resolves the "deployed by DDL, not by
artifact" complaint against option A in ADR-001.

```
db/migration/
  V001__baseline_landing_schema.sql
  V002__carli_core_tables.sql
  V003__idempotency_and_outbox.sql
  V004__partition_inspection_detail.sql
  R__fn_get_inspection_steps.sql        ← edited in place, re-runs on change
  R__fn_calculate_estimate_totals.sql
  R__vw_vehicle_summary.sql
```

**Zero-downtime rule: expand → migrate → contract**, never a breaking change in
one release. Renaming a column is three deployments (add new + dual-write,
backfill + switch reads, drop old), not one `ALTER`. Full mechanics in
[04 — Data Layer](./04-data-layer.md).

---

## 2.2 Decision summary

| ADR | Decision | Primary driver | Main cost accepted |
|---|---|---|---|
| 001 | Hybrid Java + selective PL/pgSQL | Testability without losing set-based perf | Two languages |
| 002 | Strangler fig, endpoint-by-endpoint | Unknown business rules (R1) | 6–9 month dual-run |
| 003 | Log-based CDC | Correctness; reversibility | Connector ops complexity |
| 004 | `landing` + `carli` two-schema | Decouple sync from redesign | Transform layer to maintain |
| 005 | Transactional outbox → Kafka | Dual-write is unsolvable otherwise | Eventual consistency for async effects |
| 006 | Okta OIDC + PKCE + BFF | Header identity is unauthenticated | Extra hop, stateful BFF |
| 007 | Caffeine + Redis, reference data only | D-7; bounded blast radius | Staleness on master data |
| 008 | Flyway job, `R__` for functions | Safe rollouts; functions as source | Extra pipeline stage |

---

**Next:** [03 — Backend Design: structure, execution flow, idempotency](./03-backend-design.md)
