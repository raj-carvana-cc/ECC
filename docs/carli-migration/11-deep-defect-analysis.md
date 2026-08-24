# 11 — Deep Defect Analysis (Second Pass)

> A second, exhaustive pass over `XXVPS_UI_INSPECTION_PKG` (7,226 lines) and the
> complete 83-endpoint ORDS surface — covering the code paths the first pass
> ([doc 01](./01-current-state-analysis.md)) sampled rather than read in full.
>
> **This pass found eight further defects, three of them more severe than
> anything in the first pass**, including one data-loss bug and one injection
> vector. It also corrects two figures from doc 01.
>
> Numbering continues from doc 01 (D-1 … D-9).

---

## Severity summary

| # | Defect | Severity | Class |
|---|---|---|---|
| **D-10** | Compensating deletes destroy procurement records, with **inverted retention logic** | **Critical** | Data loss |
| **D-11** | SQL injection into `DBMS_SCHEDULER` job actions from HTTP parameters, 3 sites | **Critical** | Security |
| **D-12** | Hand-rolled materialized view: `TRUNCATE` + rebuild, non-atomic | **High** | Availability |
| **D-13** | 46 `WHEN OTHERS` handlers, 18 `RAISE`s — ~28 swallow silently | **High** | Correctness |
| **D-14** | `DBMS_SCHEDULER` used as an async task queue | **Medium** | Architecture |
| **D-15** | API surface incoherence: identifiers under 4–5 names across 3 locations | **Medium** | Contract |
| **D-16** | Offset pagination on the primary vehicle grid | **Medium** | Performance |
| **D-17** | `userName` as a query parameter on a roles endpoint (IDOR) | **Medium** | Security |

### Corrections to doc 01

Two figures in doc 01 were understated. They matter, so they're corrected here
rather than quietly:

| Doc 01 said | Actual | Where |
|---|---|---|
| "Nine `COMMIT` statements appear in the package body" | **12 live** (13 including one commented out), **5 of them inside `complete_inspection` alone** | D-4 |
| "Optimistic concurrency already exists" (listed under *what the system gets right*) | True but materially incomplete: **only 9 of 40** mutating endpoints declare `If-Match`, and **`complete-inspection` is not one of them** | §1.4 |

The second correction changes migration scope: optimistic concurrency isn't
being *ported*, it's being *introduced* on 31 endpoints that never had it.

---

## D-10 (Critical) — Compensating deletes for the D-1 race destroy procurement records, and the two branches disagree

**Location:** lines 4886–4941, inside `complete_inspection`. Tagged `V5.51`.

This is the most consequential finding in either pass. It is the *response* to
D-1 — and it is worse than the bug it compensates for.

Recall from doc 01 that the broken compare-and-swap lets two concurrent
completions both create an estimate. Rather than fix the CAS, v5.51 added code
that **deletes the surplus estimates after the fact**:

```sql
BEGIN
    select min(xeh.est_hdr_id), count(1)
      into v_min_Est_hdr_id, v_est_count
      from xxvps_est_hdr xeh
     where XEH.SOURCE_REF_COL IN ('Inspection')
       and xeh.INVENTORY_ITEM_ID = lv_inv_item_id
       and xeh.ORGANIZATION_ID   = lv_org_id
    having count(1) > 1;
EXCEPTION
    WHEN NO_DATA_FOUND THEN NULL;
END;

if v_est_count = 2 then
    delete from xxvps_Selected_panels  where EST_OP_MAPPING_ID  in (... EST_HDR_ID = v_min_Est_hdr_id);
    delete from xxvps_po_distributions where EST_PART_MAPPING_Id in (... EST_HDR_ID = v_min_Est_hdr_id);
    delete from XXVPS_EST_part_Details where EST_HDR_ID = v_min_Est_hdr_id;
    delete from XXVPS_EST_op_Details   where EST_HDR_ID = v_min_Est_hdr_id;
    delete from XXVPS_EST_HDR          where EST_HDR_ID = v_min_Est_hdr_id;   -- ← deletes the OLDEST
end if;

if v_est_count > 2 then
    for rec in (select est_hdr_id from xxvps_est_hdr xeh
                 where ... and est_hdr_id > v_min_Est_hdr_id)                  -- ← deletes ALL BUT the oldest
    loop
        delete ... (same five tables) ...
    end loop;
end if;
```

### Defect 10a — the two branches implement opposite retention policies

Read the delete predicates side by side:

| Duplicate count | Predicate | Effect | Survivor |
|---|---|---|---|
| exactly 2 | `EST_HDR_ID = v_min_Est_hdr_id` | deletes the **minimum** id | the **newest** estimate |
| 3 or more | `est_hdr_id > v_min_Est_hdr_id` | deletes everything **above** the minimum | the **oldest** estimate |

With two duplicates it keeps the newer one. With three or more it keeps the
oldest. These are contradictory rules, so **at least one branch is wrong by
definition** — and both branches destroy data irreversibly. There is no
comment, ticket reference, or changelog entry explaining the asymmetry, which
strongly suggests it is unintentional rather than a deliberate policy.

### Defect 10b — it deletes purchase-order distributions

```sql
delete from xxvps_po_distributions where EST_PART_MAPPING_Id in (...);
```

`xxvps_po_distributions` holds purchase-order distribution records — procurement
data. If parts were ordered against the estimate being cleaned up, this deletes
the link between the ordered part and the purchase order. Money may already be
committed with a supplier; the row recording it is removed to tidy up after a
race condition.

There is also no check for *which* estimate a user actually worked on. The
surviving estimate is chosen by id ordering, not by activity, line count,
approval state, or whether a PO exists. If the technician spent twenty minutes
building up the estimate that happens to lose the id comparison, that work is
deleted.

### Defect 10c — hard deletes with no audit trail

Five tables, hard `DELETE`, no soft-delete flag, no audit row, no archive. The
only record that anything happened is a `log_info` line added later in v5.54
(*"Add log for cleanup added in v5.51"*) — which is itself evidence that the
team could not tell what this code was destroying and added logging to find out.

Note the tension with v5.83 (17-Feb-2026): *"Mark deleted lines as soft delete
and ignore at the time of completion."* The team moved to soft deletes elsewhere;
this cleanup still hard-deletes across five tables.

### Defect 10d — `v_est_count` relies on an uninitialised NULL

`v_est_count NUMBER;` (line 4578) has no initialiser, so it starts NULL. In the
normal single-estimate case the `HAVING count(1) > 1` returns no rows, raising
`NO_DATA_FOUND`, whose handler does `NULL` — leaving `v_est_count` NULL. Both
`NULL = 2` and `NULL > 2` evaluate to unknown, so the deletes are skipped.

It works, but by accident. Anyone later adding an initialiser (`v_est_count := 0`
seems harmless) or reordering the block changes nothing — but anyone assigning
the variable earlier in the procedure would arm the deletes on the normal path.
The safety of destroying procurement records currently rests on a variable
happening to be NULL.

### Why this matters for the migration

This is the clearest possible argument for the target design, and it reframes
the whole project. The sequence was:

1. A compare-and-swap guard was written but its result never checked (D-1).
2. That produced duplicate estimates.
3. Rather than check the rowcount, compensating deletes were added (D-10).
4. Those deletes cascade into procurement data, with contradictory retention rules.
5. Logging was later added to observe what the deletes were removing (v5.54).

**Four releases of increasing complexity, all downstream of one unchecked return
value.** The target design deletes nothing: the CAS makes the second estimate
impossible, so there is never a duplicate to clean up. Removing the cleanup code
is a *consequence* of fixing the race, not a separate task.

> **Immediate recommendation, independent of the migration.** Query for
> historical executions of this path (the v5.54 `log_info` messages
> `'Deleting child records%'`) and reconcile the deleted `est_hdr_id`s against
> purchase-order records. If any deleted estimate had PO distributions, there is
> a procurement reconciliation problem in production today. This should be
> checked before the migration, not during it.

---

## D-11 (Critical) — SQL injection into `DBMS_SCHEDULER` job actions

**Locations:** three sites; two in `create_est_rec`, one in `complete_inspection`.

HTTP-supplied values are string-concatenated into PL/SQL blocks which are then
executed as database scheduler jobs.

### Site 1 — line 3866, `create_est_rec`

```sql
DBMS_SCHEDULER.create_job(
    job_name   => 'ENZO' || r.est_op_mapping_id,
    job_type   => 'PLSQL_BLOCK',
    job_action => 'BEGIN xxvps_enzo_pkg.call_enzo_with_prompt(''' ||
                   p_stock_number || ''',''' ||                          -- ← NOT escaped
                   REPLACE(r.enzo_prompt,'''','''''') || ''',' ||        -- ← correctly escaped
                   r.est_op_mapping_id || '); END;',
    enabled    => TRUE);
EXCEPTION
    WHEN OTHERS THEN NULL;                                               -- ← silent
```

The `REPLACE(r.enzo_prompt,'''','''''')` is the **correct** Oracle
quote-doubling idiom, applied to the adjacent interpolated value in the very
same expression. `p_stock_number` — which arrives directly from the `stockNo`
HTTP query parameter — has no such treatment.

This is the same signature as D-1: the correct idiom is present in the same
statement and inconsistently applied.

### Site 2 — line 4228, `create_est_rec`

```sql
l_sql_stmt := 'BEGIN DBMS_SCHEDULER.CREATE_JOB(JOB_NAME => ''ENZO'||lv_new_est_op_id||''',
   JOB_TYPE => ''PLSQL_BLOCK'', ENABLED => TRUE,
   JOB_ACTION =>''BEGIN
       xxvps_enzo_pkg.call_enzo_with_prompt('''''||p_stock_number||''''','''''||l_enzo_prompt||''''','||lv_new_est_op_id||');
   END;''); END;';

EXECUTE IMMEDIATE l_sql_stmt;
```

Worse than site 1: **neither** `p_stock_number` nor `l_enzo_prompt` is escaped,
and the whole thing goes through `EXECUTE IMMEDIATE` — so the injection has two
levels of quoting to exploit and two candidate sources. `l_enzo_prompt` is read
from `xxvps_op_group_imo.enzo_prompt`, making it a second-order vector: an
administrator editing configuration data can inject code that executes later
under another user's request.

The following `WHEN OTHERS` handler logs `l_sql_stmt` and does not re-raise, so a
malformed attempt is recorded and execution silently continues.

### Site 3 — line 4950, `complete_inspection` (v5.41)

```sql
lv_job_action := 'DECLARE
  P_ORG VARCHAR2(200);
  P_STOCK_NUMBER VARCHAR2(200);
  ...
BEGIN
  P_ORG := '''||p_org||''';                      -- ← NOT escaped
  P_STOCK_NUMBER := '''||p_stock_number||''';    -- ← NOT escaped
  XXVPS_UI_ATTACH_COMMENTS_PKG.BULK_UPDATE_RELATED_COLUMNS(...);
  commit;
END;';

DBMS_SCHEDULER.create_job(
    job_name   => 'XXVPS_COMMENT_REL_COL_UPD_INSP_CMPLT_'||p_stock_number||'_'||...,
    job_action => lv_job_action, enabled => TRUE);
```

Both `p_org` and `p_stock_number` — the `org` and `stockNo` query parameters of
`POST /inspection/complete-inspection` — are interpolated unescaped. The stock
number is additionally concatenated into the `job_name`.

### Exploitability

**Aggravating factors:**

- Both values originate in HTTP query parameters on endpoints reachable by any authenticated user (and, pre-Okta, by anyone who can reach ORDS at all — identity is an unauthenticated header, see doc 01 §1.2).
- Both are declared as `VARCHAR2` (`xxvps_items_master.stock_number%TYPE`), so arbitrary text is accepted by the type system.
- **There is no input validation anywhere in the package**: zero occurrences of `REGEXP_LIKE`, `VALIDATE_CONVERSION`, or `DBMS_ASSERT` across all 7,226 lines.
- `DBMS_SCHEDULER` jobs execute **asynchronously**, under the job owner's privileges (the `XXVPS_DEV` schema owner), and outside the request's transaction — so injected code runs detached from any request-scoped controls and after the HTTP response has been returned.
- The surrounding exception handlers swallow, so failed attempts do not surface as errors.

**Mitigating factors, stated honestly:**

- Stock numbers are numeric in practice (`2001873748`), so ordinary traffic never exercises the quoting.
- Whether the VBCS client or an ORDS-layer validation constrains `stockNo` before it reaches PL/SQL could not be determined from the artifacts provided — the ORDS module definitions were not in the export. **This needs checking**; it is the difference between "defence in depth is missing" and "there is an exploitable path today."
- Reaching site 1 or 2 additionally requires `enzo_enabled = 'Y'` on the organization and `enzo_active = 'Y'` on the operation group.

I have deliberately not constructed a working payload. The finding is the
missing escaping and missing validation, which is remediable without one.

### Remediation

**Before the migration** (this is not a migration task — it is a live system):

1. Validate `stockNo` and `org` at the ORDS layer *and* in PL/SQL — `REGEXP_LIKE(p_stock_number,'^[0-9]{1,20}$')`, raising on failure.
2. Apply `DBMS_ASSERT.enquote_literal` or `REPLACE(x,'''','''''')` to every interpolated value at all three sites — matching what site 1 already does for `enzo_prompt`.
3. Prefer eliminating the dynamic construction entirely: `DBMS_SCHEDULER.set_job_argument_value` passes arguments as *data* rather than as concatenated text, which removes the vector structurally.

**In the target architecture** the whole pattern disappears. These three sites
exist only because PL/SQL needed a way to run work asynchronously. That is the
transactional outbox plus a Kafka consumer ([§3.6](./03-backend-design.md),
[§6.5](./06-caching-kafka-async.md)) — parameters travel as typed fields in a
JSON payload and are never concatenated into executable text. **The injection
class is removed by the architecture, not patched.**

---

## D-12 (High) — Hand-rolled materialized view with a non-atomic refresh

**Location:** lines 5211–5265, `insp_step_master_insert`. Tagged `v5.26` — one of
the three performance fixes on the endpoint discussed as D-7.

```sql
procedure insp_step_master_insert as
begin
    execute immediate 'truncate table xxvps_insp_op_grp';       -- DDL → implicit COMMIT
    execute immediate 'truncate table xxvps_insp_op_grp_ui';    -- DDL → implicit COMMIT

    for i in (select * from xxvps_organization) loop
        insert into xxvps_insp_op_grp    (...) SELECT DISTINCT ... ORDER BY TO_NUMBER(op.op_grp_code);
        insert into xxvps_insp_op_grp_ui (...) SELECT ... FROM XXVPS_INSP_UI_TEMP res ...;
    end loop;
end;
```

This is a materialized view implemented by hand. Both target tables are read by
`get_insp_steps_master` (lines 439, 451, 457), the endpoint serving the
inspection UI.

**Defect 12a — readers see empty tables during the rebuild.** `TRUNCATE` is DDL
and issues an implicit `COMMIT`, so the emptying is immediately visible to every
other session. There is no transaction isolating the truncate from the reload.
Any user loading the inspection screen between the `TRUNCATE` and the end of the
loop gets missing or partial operation groups — silently, with no error.

**Defect 12b — a mid-loop failure is unrecoverable.** Because `TRUNCATE`
already committed, a failure on organization *n* leaves the tables containing
data for organizations 1…*n−1* and nothing for the rest. There is no rollback
available. The tables remain wrong until someone notices and re-runs the
procedure.

**Defect 12c — `ORDER BY TO_NUMBER(op.op_grp_code)`.** `op_grp_code` is a
character column concatenated as text elsewhere in the same statement
(`op.op_grp_code || ' ' || op.op_grp_desc`). `TO_NUMBER` on it raises
`ORA-01722` for any non-numeric code — a data-dependent failure waiting on the
first alphanumeric operation group. The `ORDER BY` is also pointless: it orders
rows within an `INSERT ... SELECT`, and heap insert order confers no guarantee on
subsequent read order.

**Defect 12d — a hardcoded organization id remains in a comment**
(`and organization_id = 300000140747257`, v5.20) — a debugging leftover in
shipped source.

### Target

```sql
CREATE MATERIALIZED VIEW carli.mv_inspection_op_group AS ...;
CREATE UNIQUE INDEX ux_mv_insp_op_group ON carli.mv_inspection_op_group (organization_id, inspection_step_id, op_grp_code);

REFRESH MATERIALIZED VIEW CONCURRENTLY carli.mv_inspection_op_group;
```

`REFRESH ... CONCURRENTLY` builds the new contents and swaps atomically **without
blocking readers** and without an intermediate empty state. It requires the
unique index, which is why that index is not optional. Combined with the Redis
cache from ADR-007, the endpoint that needed three rounds of manual tuning
becomes a declarative view plus a cache entry.

This is a satisfying migration story to be able to tell: three performance
fixes, a hand-rolled refresh with an availability hole, and a latent
`ORA-01722` — all replaced by two declarative statements that the database
maintains correctly.

---

## D-13 (High) — Exception handlers that swallow

Whole-package counts:

| Metric | Count |
|---|---|
| `WHEN OTHERS` handlers | **46** |
| `RAISE` / `RAISE_APPLICATION_ERROR` statements | **18** |
| Fully silent (`WHEN OTHERS THEN NULL;`) | **3** (lines 250, 3876, 4441) |
| Silent-with-fallback (`WHEN OTHERS THEN <var> := NULL;`) | 1 (line 1212) |

Roughly **28 handlers log-and-continue without re-raising.** Doc 01's D-2
identified this pattern at two specific sites; it is in fact the dominant
error-handling style in the package.

The consequence is uniform: an operation fails, the failure is written to a log
table, and the procedure continues with incomplete state — then returns success
to the caller. The HTTP response is 200. The client has no way to know anything
went wrong, and neither does the user.

Line 3876 is the most striking, sitting directly on the injection site:

```sql
EXCEPTION
    WHEN OTHERS THEN NULL;
```

**Target rule** (§3.6, and enforced rather than documented): a catch block must
either handle the exception semantically — meaning it changes program behaviour
in a way a test asserts — or rethrow. "Log and continue" is not handling. The
`GlobalExceptionHandler` maps domain exceptions to RFC 9457 problem responses so
failures reach the caller as 4xx/5xx with a machine-readable type, and an
ArchUnit test fails the build on an empty catch block.

---

## D-14 (Medium) — `DBMS_SCHEDULER` as an async task queue

Across the package, `DBMS_SCHEDULER.create_job` is used to fire
work asynchronously: one job per estimate operation for the Enzo prompt calls,
one per completion for the bulk comment-column update.

As a task queue this has no retry policy, no dead-letter path, no backoff, no
concurrency limit, no idempotency, and no observability beyond the scheduler's
own views. A failed job is a row in `DBA_SCHEDULER_JOB_RUN_DETAILS` that nobody
is watching. Job creation writes to the data dictionary, so a high-volume day
means dictionary churn on the transactional database.

It also explains why D-11 exists at all: string-built PL/SQL was the available
mechanism for deferring work from inside a transaction.

**Target:** the transactional outbox → Kafka → idempotent consumers, with retry,
exponential backoff with jitter, DLQ, and consumer-lag metrics
([§6.5–6.8](./06-caching-kafka-async.md)). Same capability, with the operational
properties a queue needs — and, as noted in D-11, the injection class removed
structurally.

---

## D-15 (Medium) — API surface incoherence

Measured across all 83 paths / 40 mutating operations.

### The vehicle identifier appears under 4 names in 3 locations

| Name | Query | Header | Path |
|---|---|---|---|
| `stockNo` | 32 | 15 | 4 |
| `stockNumber` | 7 | 1 | — |
| `stockNoVIN` | 1 | — | — |
| `p_stockno` | 1 | — | — |

### The organization appears under 5 names in 2 locations

| Name | Query | Header |
|---|---|---|
| `org` | 39 | 15 |
| `organizationCode` | 5 | — |
| `orgCode` | 2 | 2 |
| `orgName` | 1 | — |
| `p_org` | 1 | — |

`userName`: query 18×, header 15×.

### Specific consequences

**Business identifiers in headers (15 endpoints each for `stockNo`/`org`).**
Headers are for transport and metadata. Putting the resource identity there means
the URL no longer identifies the resource: HTTP caching cannot key on it, access
logs and traces do not show which vehicle a request touched, requests are not
reproducible from a log line, and a load balancer cannot route or shard on it.

**The same resource uses different conventions per method.** `GET /build-dtls/build-dtls`
takes `org`/`stockNo` as **query** parameters; `POST` to the identical path takes
them as **headers**. Likewise `cosmetic-dtls` and `detail-dtls`. A client must
special-case parameter placement per verb.

**One endpoint declares `userName` in both locations.**
`POST /cosmetic-dtls/cosmetic-deleteop` declares it as a header *and* a query
parameter, with no documented precedence. Whichever the PL/SQL binding reads, the
other is silently ignored — and on a delete operation, the recorded actor may not
be the actual actor.

**`action` as a verb discriminator (10 endpoints).** `POST /build-dtls/build-dtls`
with an `action` header multiplexes several operations through one URL. This
defeats URL-based authorization — you cannot write `@PreAuthorize` per operation
when the URL does not identify the operation — and makes per-operation rate
limits, metrics and audit impossible without parsing the header. Authorization
granularity is a direct casualty.

**Database parameter names leaked into the public contract.**
`GET /est/three-square` takes `p_stockno` and `p_org` — the PL/SQL formal
parameter names, `p_` prefix included. The HTTP contract is an accident of the
procedure signature.

**A log payload passed as query parameters.** `POST /commonutils/uiLog` takes
`payload`, `detailedMessage`, `statusCode` and six more as **query parameters**.
Query strings face length limits (commonly 4–8 KB at the server or proxy), so
large payloads truncate or 414; and the full payload lands in every access log
and proxy log along the path — a logging endpoint that leaks its own content into
infrastructure logs.

**A typo is load-bearing.** `POST /isssue/issue-details` — three s's — coexists
with `/issueV2/issue-details`. The misspelling is part of the production
contract.

**Three generations of panel endpoints coexist:** `GET /vehicle-panels`,
`GET /panelOperations`, `GET /vehiclePanelsV2` — evolution without deprecation.

**Two lookup mechanisms:** `GET /master-data/lookup-values/{lookupType}` (path
parameter) and `GET /commonutils/lookUpValues` (`lookUpType` **header**) — same
job, different designs, differing capitalisation.

**Nine endpoints declare no parameters at all**, including
`GET /inspection/inspectionSteps` — although the underlying
`get_insp_steps_master` requires `p_org`. The OpenAPI export is stale relative to
the implementation, which matters because it is the contract the React client
will be generated from. **Every endpoint's real contract must be verified
against the ORDS module definition before generating clients** — the export
cannot be trusted as the source of truth.

### Target

Canonical, versioned, resource-oriented, with identifiers in the path:

```
GET    /api/v1/organizations/{org}/vehicles/{stockNumber}/inspection
POST   /api/v1/organizations/{org}/vehicles/{stockNumber}/inspection/details
POST   /api/v1/organizations/{org}/vehicles/{stockNumber}/inspection:complete
GET    /api/v1/organizations/{org}/master-data/lookups/{lookupType}
```

One name per concept (`stockNumber`, `organizationCode`), identifiers in the
path, verbs in the method (or an explicit `:action` suffix where a resource verb
genuinely does not fit), `userName` **removed entirely** — identity comes from
the JWT (doc 05). During strangler-fig the legacy shapes are preserved behind an
adapter layer so the existing VBCS client keeps working; the canonical form is
what the React client consumes.

---

## D-16 (Medium) — Offset pagination on the primary vehicle grid

```
GET /rp/vehicle?status=&workarea=&stockNoVIN=&org=&allPrtsDlvrd=&count=&recOffset=
```

`count` + `recOffset` is offset pagination, serving the Vehicle Summary grid —
the application's landing screen and its highest-traffic query.

Two problems. **Cost grows with depth:** `OFFSET 10000` requires the database to
produce and discard 10,000 rows before returning any. Latency degrades linearly
with page depth, and it is the *server* doing the discarding.
**Results are unstable under concurrent writes:** if a row is inserted or a
status changes between page 3 and page 4, rows shift across the boundary and the
user silently skips or re-sees records — on a screen whose entire purpose is
tracking which vehicles need attention.

**Target: keyset (cursor) pagination.**

```sql
SELECT ... FROM carli.vehicle_summary
 WHERE organization_id = :org
   AND (last_updated_at, stock_number) < (:cursorTs, :cursorStock)   -- row-value comparison
 ORDER BY last_updated_at DESC, stock_number DESC
 LIMIT :pageSize;
```

Constant cost per page regardless of depth, given an index on
`(organization_id, last_updated_at DESC, stock_number DESC)`, and stable under
concurrent modification. The trade-off to state: keyset cannot jump to an
arbitrary page number. For an operational worklist that is scrolled, not
paginated to page 47, that is the right trade — and the current UI (per the
screenshot) is a scrolling grid with filters, so nothing is lost.

---

## D-17 (Medium) — Role lookup keyed on a client-supplied username

```
GET /carfix/userRoles?userName=&instanceName=
```

The username whose roles are returned is a **client-supplied query parameter**,
and (per doc 01 §1.2) there is no authenticated identity to compare it against.
Any caller can enumerate any user's role assignments — a straightforward IDOR,
and a useful reconnaissance primitive for finding which accounts hold
`CentralApprover` or `Super_User`.

The same shape appears on `GET /locations?user=` and `GET /userpref?user=`
(`PUT /userpref?user=` is worse — writing another user's preferences).

**Target:** these endpoints take **no** user parameter. The subject is the JWT
`sub`:

```java
@GetMapping("/api/v1/me/roles")
public RolesResponse myRoles(@AuthenticationPrincipal Jwt jwt) { ... }
```

Reading another user's roles becomes a distinct, separately-authorized
administrative endpoint (`GET /api/v1/users/{id}/roles`, `ROLE_SUPER_USER`
only). The general rule: **an endpoint must never accept the identity it is
about as a parameter.**

---

## Consolidated impact on the plan

| Defect | Changes to the plan |
|---|---|
| D-10 | Pre-migration production reconciliation of deleted estimates against PO records. The cleanup code is *deleted*, not ported — it exists only to compensate for D-1. |
| D-11 | Escaping + validation patch on the **live system now**, ahead of migration. Confirms the outbox/Kafka decision (ADR-005) as a security control, not only an architectural one. |
| D-12 | `get_insp_steps_master` becomes a materialized view with `REFRESH CONCURRENTLY` + Redis, not a ported procedure. Phase 1 scope grows slightly. |
| D-13 | ArchUnit rule banning empty catch blocks; RFC 9457 error contract mandatory from phase 1. |
| D-14 | Reinforces the outbox; the Enzo and bulk-comment jobs become Kafka consumers in phase 3. |
| D-15 | An **API adapter layer** is required in the routing facade to preserve legacy shapes for the VBCS client while exposing canonical ones to React. This is new work not costed in doc 08's phase 0 and should be added. Also: every endpoint contract must be verified against the ORDS module definitions, since the OpenAPI export is demonstrably stale. |
| D-16 | Keyset pagination in the phase 1 vehicle-search endpoint, with the supporting composite index. |
| D-17 | `/me`-style endpoints from phase 1; the shadow-auth stage (doc 05 §5.7) should also alarm on any request whose `userName`/`user` parameter disagrees with the JWT subject — a direct detector for existing abuse. |

### Revised risk note

Doc 08 estimates phase 0 at 6–8 weeks. D-15 adds the adapter layer and a
contract-verification exercise across 83 endpoints against ORDS module
definitions that were **not** in the provided export. Until those definitions are
available, phase 0 should be treated as **8–10 weeks** with the endpoint audit as
an explicit deliverable. This is the second artifact gap worth closing early,
alongside the missing PL/SQL packages noted in the README.

---

**See also:** [10 — Complete API Surface Catalogue](./10-api-surface-catalogue.md) ·
[01 — Current State Analysis](./01-current-state-analysis.md) ·
[03 — Backend Design](./03-backend-design.md)
