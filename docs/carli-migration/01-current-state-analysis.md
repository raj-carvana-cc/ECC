# 01 — Current State Analysis (Evidence-Based)

> Every claim in this document is traceable to a line in the artifacts provided:
> `XXVPS_UI_INSPECTION_PKG` (spec + body, 7,226 lines), `xx_email_sublet_ops`,
> the VBCS export `recon-vehicle-development`, and the APEX/ORDS screenshots.
>
> **Read this first.** The target architecture in doc 02 is not a generic
> "modernize to Spring Boot" template — each decision is a direct response to a
> defect or constraint catalogued here. In an interview, *this* is the document
> that proves you understood the system before you replaced it.

---

## 1.1 What the system does

Carli is Carvana's vehicle reconditioning workflow system. A vehicle (identified
by `STOCK_NUMBER`) flows through work areas:

```
INSPECTION → ESTIMATE → (AUDIT) → PARTS → BUILD → QC → Ready
```

The status codes are visible in the package body and the UI screenshot:

| Code | Meaning |
|------|---------|
| `INSP_PNDG` | Inspection Pending |
| `INSP_IP` | Inspection In Progress |
| `INSP_CMPLT` | Inspection Complete |
| `EST_PNDG` | Estimate Pending |
| `AUDIT_PNDG` | Audit Pending |
| `INSP_CMPLT_DUPLICATE` | *Error code returned on a detected duplicate completion* |

Business scale indicators from the artifacts: 64 ORDS modules, 12 privileges,
17 roles at the ORDS layer, 7 application roles in VBCS, ~40 core tables
referenced by the inspection package alone, and a multi-site deployment
(`p_org_code` / `organization_code` is a parameter on essentially every
procedure — PHX-IC visible in the UI).

## 1.2 Current topology

```
┌──────────────┐     HTTPS      ┌─────────────────┐    JDBC-in-process   ┌──────────────────┐
│  VBCS (UI)   │ ─────────────► │  ORDS           │ ───────────────────► │  Oracle ATP      │
│  Oracle JET  │  ?org=&stockNo │  (APEX-managed) │   PL/SQL invocation  │  XXVPS_DEV schema│
│  22 fragments│  userName hdr  │  64 modules     │                      │  ~40 tables      │
└──────────────┘                └─────────────────┘                      │  PL/SQL packages │
                                                                          └────────┬─────────┘
                                                                                   │ UTL_HTTP
                                                                                   ▼
                                                                    LARS / GCP pricing / FUSS
```

Critically: **ORDS is not an application tier.** It is a thin declarative
mapper from URI → PL/SQL block. There is no service layer, no validation layer,
no orchestration layer. All of it lives in the database.

### API surface (from `services/ORDS/openapi3.json`)

83 endpoint paths. Grouped by domain:

| Domain | Paths | Examples |
|--------|-------|----------|
| Inspection | 10 | `/inspection/insp-dtls`, `/inspection/complete-inspection`, `/inspection/bt-actuals` |
| Estimate | 8 | `/est/est-details`, `/est/submit-action`, `/estapprove/estimate_post` |
| Common utils | 17 | `/commonutils/lookUpValues`, `/commonutils/tireDetails` |
| Master data | 5 | `/master-data/operations`, `/master-data/lookup-values/{lookupType}` |
| Issues | 6 | `/issueV2/issue-details`, `/issueV2/validate-tires` |
| Comments/attachments | 5 | `/uiComments/comments`, `/uiComments/saveFussData` |
| Build/cosmetic/detail | 6 | `/build-dtls/build-dtls`, `/cosmetic-dtls/cosmetic-dtls` |
| Vehicle/panels/other | 26 | `/vehicle/{stockNo}`, `/vehiclePanelsV2`, `/rp/vehicle-search` |

Observations that shape the target design:

1. **Identity is a header string.** `userName` is passed as an HTTP header (or a
   query parameter — it varies) on every mutating endpoint and written straight
   into `CREATED_BY` / `LAST_UPDATED_BY`. There is no cryptographic binding
   between the caller and that value.
2. **Optimistic concurrency exists, but only on 9 of 40 mutating endpoints
   (22.5%)** — `If-Match` is declared on `saveInspection`, `startInspection`,
   `postEstimate` and six others. It maps 1:1 onto JPA `@Version`, so the
   concept is in the team's vocabulary. But coverage is sparse and, critically,
   **`complete-inspection` is not among them** — the endpoint with the actual
   race condition (D-1) has no concurrency control at the API layer either. So
   this is not being *ported*; it is being *introduced* on 31 endpoints.
   Full coverage table: [doc 11 §D-15](./11-deep-defect-analysis.md).
3. **`org` + `stockNo` are query params on *most* things** — a natural
   tenant/aggregate key, which becomes the Kafka partition key and cache key
   prefix. But placement is inconsistent: both appear as **headers** on 15
   endpoints each, and the vehicle identifier appears under four different
   names. See [doc 11 §D-15](./11-deep-defect-analysis.md).
4. **Versioned path segments already appear** (`/issueV2/`, `/vehiclePanelsV2`,
   `panelOperations` vs `/vehiclePanelsV2`) — evidence of in-place API evolution
   without a versioning strategy. The target gets explicit `/api/v1/`.

### Frontend surface (from `webApps/webapp`)

22 fragments, 48 action chains, 2 flows, 3 pages. Largest fragments by line count:

| Fragment | Lines | Migrates to |
|----------|-------|-------------|
| `wc-operation-rv` | 5,397 | Work-center operations feature module |
| `issues` | 4,844 | Issues feature module |
| `inspection` | 4,156 | Inspection feature module |
| `estimate` | 3,073 | Estimate feature module |
| `diagnostic` | 2,909 | Diagnostics feature module |
| *(17 more)* | ~14,000 | — |

A VBCS "fragment" is a self-contained unit with its own variables, action
chains and REST calls — conceptually very close to a React feature folder with
its own hooks and query definitions. This is a fortunate correspondence and is
the basis of the frontend plan in doc 07.

---

## 1.3 Defect catalogue

> **This is the first pass (D-1 … D-9), based on targeted reading of the
> package body.** A second, exhaustive pass over the remaining code paths and
> the complete 83-endpoint surface found **eight further defects (D-10 … D-17)**,
> three of them more severe than anything below — including a data-loss bug and
> an injection vector. It also corrects two figures in this document.
> **See [doc 11 — Deep Defect Analysis](./11-deep-defect-analysis.md).**

These are not hypothetical. Each is cited to a line number and each drives a
specific decision in the target architecture.

### D-1 (Critical) — The parallel-completion guard does not work

**Location:** `xxvps_ui_inspection_pkg.plb` lines 4605–4640, procedure
`complete_inspection`.

**History:** four attempts to fix the same symptom over 13 months:

| Version | Date | Comment |
|---------|------|---------|
| v5.51 | 25-Jun-2024 | "Inspection complete action **sometimes creating multiple estimates**" |
| v5.53 | 12-Jul-2024 | "code to identify the mulitple parallel INSP_CMPLT" |
| v5.53a | 19-Jul-2024 | "handling exception" |
| v5.54 | 26-Jul-2024 | "Add log for cleanup added in v5.51" |

**The code:**

```sql
v_insp_comp_flag := 'N';
open GET_INSP_HDR_ID(p_stock_number, p_org);
fetch GET_INSP_HDR_ID into lv_insp_hdr_id;
if GET_INSP_HDR_ID%found                      -- (A)
then
    Update xxvps_insp_hdr hdr
       set hdr.INSPECTION_COMPLETE_FLAG ='I'
     where 1=1
       and hdr.INSPECTION_COMPLETE_FLAG ='N'  -- (B)
       and hdr.inspection_hdr_id = lv_insp_hdr_id;
    commit;                                    -- (C)
    v_insp_comp_flag := 'Y';                   -- (D)
    close GET_INSP_HDR_ID;
Else
    -- returns errorCode INSP_CMPLT_DUPLICATE
End if;
```

**The intent** is a compare-and-swap: line (B) means "only flip the flag if it
is still `'N'`, i.e. only if nobody else is already completing this
inspection." That predicate is correct.

**The bug** is at (A) and (D). The `IF` tests whether *the cursor returned a
row* — that is, whether an inspection header exists at all. It never tests
whether *the UPDATE modified a row*. `SQL%ROWCOUNT` is used 11 times elsewhere
in this package, so the idiom was known to the team; it is simply absent here.

**Consequence:** when two `complete-inspection` requests race, both cursors find
the header, so both take the `then` branch. The first UPDATE flips `'N'` → `'I'`
and matches 1 row. The second UPDATE matches **0 rows** — and is silently
ignored. Both set `v_insp_comp_flag := 'Y'` and both proceed to complete the
inspection and create an estimate. This is precisely the reported symptom of
VPS-4390: *multiple estimates*.

The `INSP_CMPLT_DUPLICATE` error branch can only fire when no inspection header
exists at all — a completely different condition from the one it was written to
detect.

**The one-line fix in Oracle** would have been:

```sql
IF SQL%ROWCOUNT = 1 THEN  -- I won the race
```

**Additional problems in the same block:**

- The `COMMIT` at (C) happens *before* the completion work is done. If the
  session dies between (C) and the end of the procedure, the flag is stranded at
  `'I'` and that vehicle can never be completed again. The compensating reset
  (`'I'` → `'N'`, lines 4995–5006) lives only in the `WHEN OTHERS` handler,
  which does not run if the session is killed, the connection drops, or the
  database fails over. **There is no timeout-based recovery.**
- The flag is a three-state field (`'N'`, `'I'`, `'P'`) doing the job of a
  proper state machine plus a lease.

> **This single defect justifies four decisions in the target architecture:**
> CAS-with-rowcount state transitions (§3.4), lease/timeout recovery, the
> idempotency layer (§3.5), and the transactional outbox (§3.6) — because the
> estimate creation must be an effect of a *committed* state transition, not a
> side effect executed hopefully alongside it.

### D-2 (Critical) — Idempotency by error-message string matching

**Location:** lines 2278–2327 and 6364–6474 (the pattern is duplicated).

```sql
BEGIN
    INSERT INTO xxvps_insp_details (...) VALUES (...)
    RETURNING inspection_detail_id INTO lv_new_insp_dtl_id;
Exception
When others then
    lv_sqlerrm := substr(sqlerrm, 1,1995);
    if lower(lv_sqlerrm) like '%unique%constraint%'
    then
        raise lv_duplicate_excp;
    end if;
End;
```

Two independent defects:

1. **Duplicate detection by substring match on `SQLERRM`.** This depends on the
   database's message text, which varies by version and `NLS_LANGUAGE`. Oracle
   provides `ORA-00001` / a named exception (`DUP_VAL_ON_INDEX`) for exactly
   this. Under a non-English `NLS_LANGUAGE` the match fails and the duplicate is
   silently swallowed.

2. **`WHEN OTHERS` with no `RAISE`.** If the exception is anything *other* than
   a unique-constraint violation — a check constraint, a FK violation, a
   `NOT NULL`, a datatype error, `ORA-01555` — the handler runs, the `IF` is
   false, and control **falls out of the `BEGIN` block as if the insert had
   succeeded**. `lv_new_insp_dtl_id` remains `NULL` and processing continues
   with a null key. This is silent data loss: the API returns 200 and the row is
   simply not there.

> **Drives:** typed exception handling on SQLSTATE `23505` (§3.5), a real
> idempotency-key table, and the rule that no catch block may swallow an
> exception without either handling it semantically or rethrowing.

### D-3 (High) — Synchronous outbound HTTP inside database transactions

**Location:** lines 171–212 (`UTL_HTTP` block), called from `start_inspection`
and `complete_inspection` per the v5.28 changelog ("Update vehicle acquisition
price in Carli from GCP API"). Also `xxvps_lars_intg_pkg` (v5.70, v5.82).

```sql
UTL_HTTP.set_wallet(rec_connect.wallet_path, rec_connect.wallet_pwd);
l_req := UTL_HTTP.begin_request(l_url, 'POST',' HTTP/1.1');
UTL_HTTP.set_header(l_req, 'Authorization', l_auth_code);
...
l_res := UTL_HTTP.get_response(l_req);
```

A database session holding transaction locks makes a blocking network call to a
third party. Consequences:

- Row locks are held for the full round-trip. A slow partner degrades database
  concurrency, not just one request.
- No circuit breaker, no bulkhead, no timeout policy visible.
- The database needs egress network access and wallet management — a
  significant security surface.
- Retry semantics are undefined: if the HTTP call succeeds but the transaction
  later rolls back, the external system has state the database does not.

There is also a **credential handling issue** at line 193:

```sql
-- UTL_HTTP.set_header(l_req, 'Authorization', '8f3dd5d2-e068-4f8f-885c-c855dbe7e3c5');
UTL_HTTP.set_header(l_req, 'Authorization', l_auth_code);   -- v5.30
```

The literal is commented out and replaced by a lookup (good), but the value
remains in source and therefore in version-control history. It should be treated
as compromised and rotated regardless of the migration.

> **Drives:** the transactional outbox (§3.6), Resilience4j circuit breakers on
> all integrations (§3.7), and AWS Secrets Manager with rotation (§5.6).

### D-4 (High) — Mid-procedure `COMMIT` breaks atomicity

**12 live `COMMIT` statements** appear in the package body (13 including one
commented out) — and **5 of them are inside `complete_inspection` alone**
(lines 4619, 4949, 4970, 4982, 5004), plus line 3601: *"keep existing behavior
(v5.51 in current code)"* and line 4020: *"v5.51 Added by Bipin"*.

> Corrected in the second pass — [doc 11](./11-deep-defect-analysis.md) states
> this originally as "nine", which counted only uppercase occurrences.

A single logical operation — complete an inspection, create an estimate, update
vehicle status, notify — is split across multiple transactions. A failure
partway leaves the vehicle in a state no single actor intended, and there is no
compensation logic other than the partial one in D-1.

The comment *"keep existing behavior"* is itself diagnostic: the team was aware
this was load-bearing and did not feel safe changing it. That is exactly the
class of problem a migration should resolve, and it is a strong interview
answer — you are not removing the commits because they are ugly, you are
removing them because they make the operation non-atomic and therefore
unrecoverable.

> **Drives:** one transaction boundary per use case at the application service
> layer (§3.3), with all side effects either inside it or driven from the outbox.

### D-5 (Medium) — Client-supplied change tracking

The payload carries a per-row `row_state` of `'NEW'` / `'MOD'` (lines 2274,
2326) and the server branches on it to decide INSERT vs UPDATE.

The client is authoritative about what changed. A stale or malicious client can
send `'NEW'` for an existing row (→ constraint violation, see D-2) or `'MOD'`
for a row it never loaded. The server has the data to determine this itself.

> **Drives:** server-side diffing against the loaded aggregate, with `@Version`
> to detect staleness (§3.4).

### D-6 (Medium) — 32KB payload workaround

v5.59: *"Inspection Save and Complete for more than 32k bit payloads"*. The
package includes a hand-written `blob_to_clob` chunking function (lines 106+)
because PL/SQL `VARCHAR2` caps at 32,767 bytes, so large JSON inspection
payloads must be passed as `BLOB` and reassembled 32,766 bytes at a time.

This is pure accidental complexity created by doing JSON processing inside the
database. In Spring this is a deserialized POJO with no size ceremony.

### D-7 (Medium) — Repeated performance firefighting on one endpoint

`GET_INSP_STEPS_MASTER` was performance-patched three times:

| Version | Date | Note |
|---------|------|------|
| v5.20 | 04-Jan-2023 | "Performance /ords/xxvpsprd/vps/inspection/insp-steps-master (GET)" |
| v5.26 | 02-Jun-2023 | "Performance issue - insp-steps-master (GET)" |
| v5.55 | 28-Aug-2024 | "Performance fix for GET_INSP_STEPS_MASTER" |

This endpoint serves **master data** — inspection step definitions that change
rarely and are identical for every user in an organization. Three rounds of SQL
tuning were spent on data that should never have been recomputed per request.

> **Drives:** the cache tier (§6) — this is the single clearest cache candidate
> in the system and a concrete, defensible answer to "what did you cache and
> why".

### D-8 (Medium) — Inconsistent hard-coded timezone arithmetic

In `xx_email_sublet_ops`, the same cursor uses two different offsets:

```sql
TO_CHAR((RECON_OP_COMPLETE_DATE-7/24),'MM/DD/YYYY HH24:MI:SS') completion_date_Mst
...
and trunc(RECON_OP_COMPLETE_DATE-9/24) = trunc(sysdate - 1)
```

`-7/24` (7 hours) is used for display; `-9/24` (9 hours) for the day-boundary
filter. One of these is wrong, and the report's definition of "yesterday"
silently disagrees with the timestamps it prints.

Phoenix does not observe DST so `-7` is stable *for Phoenix*, but the system is
multi-site (`p_org` is a parameter) and any site that observes DST will shift by
an hour twice a year.

> **Drives:** `TIMESTAMPTZ` everywhere, storage in UTC, per-organization IANA
> timezone (`America/Phoenix`) resolved at render time (§4.2).

### D-9 (Low/High-signal) — Error logging inside the failing transaction

`xxvps_log_pkg` is called 73 times, including from `WHEN OTHERS` handlers that
then `RAISE`. For the log row to survive the rollback it must be written in an
autonomous transaction. **PostgreSQL has no autonomous transactions**, so this
pattern cannot be ported directly — it is a genuine migration blocker that must
be designed around, not discovered late.

> **Drives:** move error logging out of the database entirely to structured
> application logs with trace correlation (§7.2). This is a question you should
> expect: *"PL/SQL used autonomous transactions for logging — what did you do in
> Postgres?"*

---

## 1.4 What the current system gets right

A credible migration proposal must acknowledge this, and interviewers notice
when a candidate only criticises:

- **Set-based data access.** Bulk `FETCH ... BULK COLLECT INTO` and single
  round-trip procedures avoid the N+1 problem that a naive ORM port would
  reintroduce. The target must preserve this — it is the core justification for
  keeping selected PL/pgSQL functions rather than going full ORM.
- **Zero network latency to data.** Logic executes adjacent to the data. Any
  application tier adds a hop; the design must earn that cost back through
  caching and batching.
- **Optimistic concurrency at the API.** `If-Match`/ETag was already in place.
- **Meticulous change history.** 90 versioned changelog entries with ticket IDs
  and authors — this is why a defect archaeology like the above is even
  possible, and it makes the strangler-fig sequencing tractable.
- **Consistent multi-tenancy.** `organization_code` threaded through every
  entry point.

## 1.5 Migration risk register

| # | Risk | Likelihood | Impact | Mitigation (doc §) |
|---|------|-----------|--------|--------------------|
| R1 | Undocumented business rules embedded in 7k lines of PL/SQL | High | High | Characterisation tests against production traffic replay (§8.2); strangler fig keeps old path live |
| R2 | Oracle→Postgres semantic drift (`''`=NULL, `NVL`, dates) silently changes behaviour | High | High | Automated differential testing, dual-run comparison (§4.3) |
| R3 | Latency regression from adding an app tier | Medium | Medium | Caching (§6), batch fetch, colocation, p99 SLO gates in CI |
| R4 | The four-times-unfixed race reappears in new code | Medium | High | CAS + rowcount, idempotency keys, explicit concurrency tests (§3.4/3.5) |
| R5 | Data divergence during parallel-run | Medium | High | CDC with reconciliation job + checksums (§4.4) |
| R6 | Okta rollout blocks users at cutover | Low | High | Shadow auth period: validate JWT but fall back to header, alarm on mismatch (§5.7) |
| R7 | Team unfamiliarity with Spring/React vs deep PL/SQL expertise | High | Medium | Pair PL/SQL authors with Java devs on the module they wrote; keep PL/pgSQL for their hot paths |

---

**Next:** [02 — Target Architecture & Decision Log](./02-target-architecture.md)
