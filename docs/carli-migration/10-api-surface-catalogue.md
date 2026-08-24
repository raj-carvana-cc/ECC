# 10 — Complete API Surface Catalogue (all 83 endpoints)

> The full ORDS surface extracted from `services/ORDS/openapi3.json`, mapped to
> target Spring endpoints with phase assignment, authorization, idempotency and
> caching decisions for each.
>
> This is the working migration backlog. Doc 02 (ADR-002) gives the sequencing
> *principle* — write-ownership grouping; this document applies it endpoint by
> endpoint.

**Legend**

| Column | Meaning |
|---|---|
| **Ph** | Migration phase (0–6, per ADR-002) |
| **Idem** | Idempotency-Key: `R` required, `o` optional, `–` n/a (safe method) |
| **Ver** | Concurrency: `V` = `@Version`/If-Match enforced, `C` = CAS state transition, `–` none needed |
| **Cache** | `L1+L2` Caffeine+Redis, `L2` Redis only, `–` never cached |
| **Role** | Minimum authority (`ASSOC`=Associate, `MGR`=Manager, `APPR`=Approver, `CAPPR`=CentralApprover, `KAPPR`=Kick_Approver, `SU`=Super_User, `SUPP`=Supplier) |

⚠️ = defect flagged in [doc 11](./11-deep-defect-analysis.md)
🔴 = highest-risk endpoint, special rollout handling

---

## Phase 1 — Master data & lookups (read-only, cacheable)

Migrated first: no writes to reconcile, proves the stack end-to-end at near-zero
risk, and immediately resolves D-7/D-12.

| Legacy | Target | Idem | Ver | Cache | Role | Notes |
|---|---|---|---|---|---|---|
| `GET /master-data/lookup-values/{lookupType}` | `GET /api/v1/master-data/lookups/{lookupType}` | – | – | L1+L2 | ASSOC | Canonical lookup endpoint |
| `GET /commonutils/lookUpValues` | *→ merged above* | – | – | L1+L2 | ASSOC | ⚠️ D-15: duplicate of the above; `lookUpType` in a **header**. Retire. |
| `GET /master-data/operations` | `GET /api/v1/organizations/{org}/operations` | – | – | L1+L2 | ASSOC | |
| `GET /master-data/getAllOperations` | `GET /api/v1/organizations/{org}/operations?opGroup=&workArea=` | – | – | L1+L2 | ASSOC | ⚠️ merge with above; filter params, not a separate path |
| `GET /master-data/workarea` | `GET /api/v1/organizations/{org}/work-areas` | – | – | L1+L2 | ASSOC | |
| `GET /master-data/vehicle-status` | `GET /api/v1/organizations/{org}/vehicle-statuses` | – | – | L1+L2 | ASSOC | |
| `GET /inspection/inspectionSteps` | `GET /api/v1/organizations/{org}/inspection-steps` | – | – | L1+L2 | ASSOC | ⚠️ **D-12** → materialized view + `REFRESH CONCURRENTLY`. ⚠️ D-15: spec declares no params but PL/SQL needs `p_org` — verify contract |
| `GET /inspection/getOpsByInspStep` | `GET /api/v1/organizations/{org}/inspection-steps/{stepId}/operations` | – | – | L1+L2 | ASSOC | ⚠️ ids in headers today |
| `GET /inspection/failure-reasons` | `GET /api/v1/master-data/failure-reasons?opGroup=` | – | – | L1+L2 | ASSOC | v5.62 |
| `GET /commonutils/common-resource` | `GET /api/v1/organizations/{org}/operations/{stdOpnId}/resources` | – | – | L1+L2 | ASSOC | |
| `GET /commonutils/unique-opn-res` | *→ merged above* (`?unique=true`) | – | – | L1+L2 | ASSOC | ⚠️ near-duplicate of previous row |
| `GET /commonutils/operationResList` | `GET /api/v1/organizations/{org}/operation-groups/{code}/resources` | – | – | L1+L2 | ASSOC | |
| `GET /commonutils/opgrp-parttype` | `GET /api/v1/master-data/operation-groups/{code}/part-types` | – | – | L1+L2 | ASSOC | |
| `GET /commonutils/non-pdr-panel-parent-ops` | `GET /api/v1/master-data/panel-parent-operations` | – | – | L1+L2 | ASSOC | ⚠️ no params declared — verify |
| `GET /panelOperations` | `GET /api/v1/organizations/{org}/panel-operations` | – | – | L1+L2 | ASSOC | ⚠️ D-15: one of 3 panel generations |
| `GET /vehicle-panels` | *→ consolidate into `/panels`* | – | – | L1+L2 | ASSOC | ⚠️ retire |
| `GET /vehiclePanelsV2` | `GET /api/v1/organizations/{org}/panels?opGroup=&resource=` | – | – | L1+L2 | ASSOC | ⚠️ canonical of the three |
| `GET /substituteOp/substituteOperations` | `GET /api/v1/organizations/{org}/substitute-operations` | – | – | L1+L2 | ASSOC | |
| `GET /returns-wb/return-reason` | `GET /api/v1/master-data/return-reasons` | – | – | L1+L2 | ASSOC | |
| `GET /parts-catalog/partsCatalog` | `GET /api/v1/master-data/parts-catalog` | – | – | L2 | ASSOC | Paginate — ⚠️ D-16 keyset |
| `GET /vehicle-info/tireSize` | `GET /api/v1/vehicles/{stockNumber}/tire-sizes` | – | – | L2 | ASSOC | |
| `GET /get-icattribute-dtls` | `GET /api/v1/organizations/{org}/ic-attributes` | – | – | L1+L2 | ASSOC | |
| `GET /locations` | `GET /api/v1/me/locations` | – | – | L2 | ASSOC | ⚠️ **D-17**: drop `user` param → JWT sub |
| `GET /carfix/userRoles` | `GET /api/v1/me/roles` | – | – | L2 | ASSOC | ⚠️ **D-17 (IDOR)**: drop `userName` param. Admin variant separate. |

**Phase 1 exit criteria:** 7 days at 100% traffic, zero shadow diffs, p99
improved versus ORDS baseline.

---

## Phase 2 — Vehicle & inspection reads

| Legacy | Target | Idem | Ver | Cache | Role | Notes |
|---|---|---|---|---|---|---|
| `GET /vehicle/{stockNo}` | `GET /api/v1/organizations/{org}/vehicles/{stockNumber}` | – | – | – | ASSOC | Returns `ETag` = aggregate version |
| `GET /rp/vehicle` | `GET /api/v1/organizations/{org}/vehicles?status=&workArea=&q=&cursor=&limit=` | – | – | – | ASSOC | ⚠️ **D-16**: offset → keyset. Primary grid; needs `(org, last_updated_at DESC, stock_number DESC)` index |
| `POST /rp/vehicle-search` | `GET /api/v1/organizations/{org}/vehicles` (criteria as query) *or* `POST .../vehicles:search` | o | – | – | ASSOC | POST-for-read; keep POST only if criteria exceed URL limits |
| `GET /vehicle-status-history/{stockNo}` | `GET /api/v1/organizations/{org}/vehicles/{stockNumber}/status-history` | – | – | – | ASSOC | |
| `GET /inspection/insp-dtls` *(GET side)* | `GET /api/v1/organizations/{org}/vehicles/{stockNumber}/inspection` | – | – | – | ASSOC | **jOOQ MULTISET tree fetch** — the N+1 killer (§3.3) |
| `GET /inspection/inspOperations` | `GET /api/v1/.../inspection/operations?diag=` | – | – | – | ASSOC | v5.58 |
| `GET /inspection/bt-actuals` | `GET /api/v1/.../inspection/brake-tire-actuals` | – | – | – | ASSOC | v5.57 |
| `GET /inspection/carinspectdata` | `GET /api/v1/.../inspection/carinspect-data` | – | – | L2 | ASSOC | v5.78/5.84 |
| `GET /diag/diagnostics` | `GET /api/v1/.../diagnostics` | – | – | – | ASSOC | ⚠️ ids in headers |
| `GET /parts/get-parts` | `GET /api/v1/.../parts?step=` | – | – | – | ASSOC | ⚠️ ids in headers |
| `GET /commonutils/tireDetails` | `GET /api/v1/vehicles/{stockNumber}/tire-details` | – | – | – | ASSOC | |
| `GET /commonutils/stock-opgrp` | `GET /api/v1/.../operation-groups` | – | – | – | ASSOC | |
| `GET /commonutils/parts-basic-info` | `GET /api/v1/organizations/{org}/po-distributions/{poDistId}/part` | – | – | – | ASSOC | |
| `GET /commonutils/ops-sublet-dtls` | `GET /api/v1/.../operations/sublet-details` | – | – | – | ASSOC | |
| `GET /pp/po-dist-history` | `GET /api/v1/po-distributions/{poDistId}/history` | – | – | – | ASSOC | |
| `GET /est/three-square` | `GET /api/v1/.../three-square` | – | – | – | ASSOC | ⚠️ **D-15**: `p_stockno`/`p_org` — PL/SQL names in the public contract |
| `GET /est/est-op-part-info` | `GET /api/v1/.../estimate/{object}/{objectId}` | – | – | – | ASSOC | |
| `GET /est/work-area-details` *(GET)* | `GET /api/v1/.../work-areas/{workArea}` | – | – | – | ASSOC | |
| `GET /issueV2/issueList` | `GET /api/v1/.../issues?source=&filterBy=` | – | – | – | ASSOC | ⚠️ all params in headers |
| `GET /issueV2/issue-details` | `GET /api/v1/issues/{issueId}` | – | – | – | ASSOC | |
| `GET /issueV2/validate-tires` | `GET /api/v1/.../tires:validate?partDesc=&qty=` | – | – | – | ASSOC | Read-only validation |
| `GET /issueV2/wcOpsExistFlag` | `GET /api/v1/.../work-centers/{wcId}/operations:exists` | – | – | – | ASSOC | |
| `GET /issueV2/wcOptions` | `GET /api/v1/.../work-center-options?from=&to=&partsRequired=` | – | – | – | ASSOC | |
| `GET /uiComments/comments` | `GET /api/v1/.../comments?category=&subCategory=` | – | – | – | ASSOC | |
| `GET /uiComments/counts` | `GET /api/v1/.../comments/counts` | – | – | L2 | ASSOC | 60s TTL |
| `GET /uiComments/getCatImageCounts` | `GET /api/v1/.../images/counts` | – | – | L2 | ASSOC | |
| `GET /uiComments/imgSelectionDtls` | `GET /api/v1/.../images/selection` | – | – | – | ASSOC | |
| `GET /build-dtls/build-dtls` *(GET)* | `GET /api/v1/.../build` | – | – | – | ASSOC | |
| `GET /cosmetic-dtls/cosmetic-dtls` *(GET)* | `GET /api/v1/.../cosmetic` | – | – | – | ASSOC | ⚠️ headers |
| `GET /detail-dtls/detail-dtls` *(GET)* | `GET /api/v1/.../detail` | – | – | – | ASSOC | ⚠️ headers |
| `GET /userpref` | `GET /api/v1/me/preferences` | – | – | L2 | ASSOC | ⚠️ **D-17**: drop `user` param |
| `GET /estapprove/appr-role` | `GET /api/v1/estimates/{estHdrId}/approval-role` | – | – | – | APPR | |
| `GET /estapprove/approver-list` | `GET /api/v1/organizations/{org}/approvers?roleType=` | – | – | L2 | APPR | ⚠️ drop `environment` param — config, not input |
| `GET /estapprove/est-vehicle-detail/{stockNo}` | `GET /api/v1/.../estimate/vehicle-detail` | – | – | – | APPR | |
| `GET /estapprove/estimation-detail` | `GET /api/v1/.../estimate/detail` | – | – | – | APPR | |
| `GET /est/est-details` *(GET)* | `GET /api/v1/.../estimate` | – | – | – | ASSOC | Returns `ETag` |

---

## Phase 3 — Inspection writes 🔴

**All of these move together** — they share write ownership of
`xxvps_insp_details`, `xxvps_insp_hdr`, `xxvps_insp_operation_dtls` and
`xxvps_insp_op_part_dtls`. Splitting them would put two systems on one table,
which CDC cannot reconcile.

| Legacy | Target | Idem | Ver | Role | Notes |
|---|---|---|---|---|---|
| `POST /inspection/start-inspection` | `POST /api/v1/.../inspection:start` | R | C | ASSOC | CAS `NOT_STARTED`→`IN_PROGRESS`; already sends If-Match |
| `POST /inspection/insp-dtls` | `PUT /api/v1/.../inspection/details` | o | V | ASSOC | Full-state replace → naturally idempotent. ⚠️ **D-5**: server diffs; drop client `row_state`. ⚠️ **D-6**: plain JSON body, no BLOB/32k ceremony |
| `POST /inspection/inspOperations` | `PUT /api/v1/.../inspection/operations` | o | V | ASSOC | v5.58 |
| `POST /inspection/bt-actuals` | `PUT /api/v1/.../inspection/brake-tire-actuals` | o | V | ASSOC | ⚠️ **D-13**: v5.65/5.66 dedupe hacks removed by a real unique constraint |
| 🔴 `POST /inspection/complete-inspection` | `POST /api/v1/.../inspection:complete` | **R** | **C** | ASSOC | 🔴 **D-1** (broken CAS), **D-10** (destructive cleanup), **D-11** (injection site 3), **D-4** (5 COMMITs). ⚠️ Has **no** If-Match today. See rollout below. |
| `POST /commonutils/vehicleStatus` | `POST /api/v1/.../status-transitions` | R | C | ASSOC | State machine — CAS, not blind update |
| `POST /commonutils/added-opns` | `POST /api/v1/.../inspection/operations` | R | V | ASSOC | |
| `POST /commonutils/upd-cmpltd-opns` | `PATCH /api/v1/.../operations:complete` | R | V | ASSOC | |
| `POST /diag/diagnostics` | `PUT /api/v1/.../diagnostics` | o | V | ASSOC | ⚠️ no If-Match today; v5.60/5.63 |
| `POST /commonutils/tireDetails` | `PUT /api/v1/vehicles/{stockNumber}/tire-details` | o | V | ASSOC | |
| `POST /commonutils/uiLog` | `POST /api/v1/telemetry/ui-events` | – | – | ASSOC | ⚠️ **D-15**: payload moves query→**body**. Better: client telemetry to CloudWatch/OTel, not the transactional DB |
| `POST /commonutils/captureUserAction` | `POST /api/v1/telemetry/user-actions` | – | – | ASSOC | Same — telemetry, not business data |
| `POST /generic/intended-op` | `POST /api/v1/.../intended-operations` | R | V | ASSOC | ⚠️ no params documented — verify |
| `POST /generic/veh-verification-update` | `PATCH /api/v1/.../verification` | R | V | ASSOC | |
| `POST /build-sheet-printed` | `POST /api/v1/.../build-sheet:mark-printed` | R | – | ASSOC | v5.75 |

### 🔴 `complete-inspection` — special rollout

The single riskiest endpoint: it carries four separate defects and creates
financial records. Per doc 08 §8.5:

1. **14 days** shadow (not 7), reconciling *state* not just responses.
2. Canary by **single organization**, not traffic percentage — blast radius is one site with a briefed ops team.
3. Dedicated dashboard: **estimates-created-per-completion must be exactly 1.00**, plus 409 rate and lease-reclaim count.
4. The D-10 cleanup code is **deleted, not ported** — with the CAS correct, duplicates cannot occur, so there is nothing to clean up. Deleting it is a consequence of the fix.
5. Explicit go/no-go with operations before each expansion.

---

## Phase 4 — Estimate & approval (financial) 🔴

| Legacy | Target | Idem | Ver | Role | Notes |
|---|---|---|---|---|---|
| `POST /est/est-details` | `PUT /api/v1/.../estimate/lines` | o | V | ASSOC | Array body; has If-Match |
| `POST /est/est-operation` | `POST /api/v1/.../estimate/operations` | R | V | ASSOC | `action` param → distinct routes (⚠️ D-15) |
| 🔴 `POST /est/submit-action` | `POST /api/v1/estimates/{id}:submit` | **R** | **C** | ASSOC | ⚠️ no If-Match today; CAS on estimate state |
| 🔴 `POST /estapprove/estimate_post` | `POST /api/v1/estimates/{id}:approve` | **R** | **C** | APPR/CAPPR/KAPPR | **`ApprovalPolicy` dollar-limit check in the domain layer** (doc 05 §5.4) |
| `POST /est/work-area-details` | `PUT /api/v1/.../work-areas/{workArea}` | o | V | ASSOC | |
| `POST /commonutils/orgUpdates` | `PATCH /api/v1/organizations/{org}` | R | V | SU | Admin — restrict |
| `PUT /commonutils/owners` | `PUT /api/v1/.../owner` | R | V | MGR | |
| `POST /commonutils/return-part` | `POST /api/v1/.../parts/{estPartId}:return` | R | V | ASSOC | |
| `POST /commonutils/ops-sublet-dtls` | `PUT /api/v1/.../operations/sublet-details` | o | V | MGR | Sublet = external spend |
| `POST /substituteOp/substitute` | `POST /api/v1/estimate-operations/{id}:substitute` | R | V | ASSOC | |

---

## Phase 5 — Remaining domains

| Legacy | Target | Idem | Ver | Role | Notes |
|---|---|---|---|---|---|
| `POST /issueV2/issue-details` | `PUT /api/v1/.../issues/{issueId}` | o | V | ASSOC | ⚠️ no If-Match today |
| `POST /isssue/issue-details` | *retire* → `/issueV2` | – | – | – | ⚠️ **D-15**: typo path (`isssue`); 410 Gone then delete |
| `POST /build-dtls/build-dtls` | `PUT /api/v1/.../build` | o | V | ASSOC | `action` header → routes |
| `POST /build-dtls/build-deleteop` | `DELETE /api/v1/.../build/operations/{id}` | R | V | ASSOC | |
| `POST /cosmetic-dtls/cosmetic-dtls` | `PUT /api/v1/.../cosmetic` | o | V | ASSOC | |
| `POST /cosmetic-dtls/cosmetic-deleteop` | `DELETE /api/v1/.../cosmetic/operations/{id}` | R | V | ASSOC | ⚠️ **D-15**: `userName` in **both** query and header — ambiguous actor on a delete |
| `POST /detail-dtls/detail-dtls` | `PUT /api/v1/.../detail` | o | V | ASSOC | |
| `POST /detail-dtls/detail-deleteop` | `DELETE /api/v1/.../detail/operations/{id}` | R | V | ASSOC | |
| `POST /panelOperations` | `PUT /api/v1/.../panels` | o | V | ASSOC | |
| `POST /uiComments/comments` | `POST /api/v1/.../comments` | R | – | ASSOC | Append-only |
| `POST /uiComments/saveFussData` | `POST /api/v1/.../images/fuss` | R | – | ASSOC | ⚠️ `orgName` naming |
| `PUT /userpref` | `PUT /api/v1/me/preferences` | o | V | ASSOC | ⚠️ **D-17**: drop `user` param — currently writes *another* user's prefs |
| `PUT /vehicle/{stockNo}` | `PATCH /api/v1/.../vehicles/{stockNumber}` | R | V | ASSOC | Has If-Match |
| `PUT /vehicle-info/vehicle-location` | `PATCH /api/v1/.../vehicles/{stockNumber}/location` | R | V | ASSOC | |

---

## Phase 6 — Decommission

| Action | Detail |
|---|---|
| ORDS modules → 410 Gone | 14 days, logging caller identity — catches forgotten integrations |
| Delete ORDS modules | Archive PL/SQL to the repo for reference |
| Oracle → read-only | 90-day retention, then archive per policy |
| Retire duplicate endpoints | `/isssue/*`, `/vehicle-panels`, `/panelOperations`, `/commonutils/lookUpValues`, `/master-data/getAllOperations`, `/commonutils/unique-opn-res` |

---

## Aggregate statistics

| Metric | Value |
|---|---|
| Total paths | 83 |
| Total operations | 96 (GET 56, POST 36, PUT 4) |
| Mutating operations | 40 |
| …with `If-Match` today | **9 (22.5%)** ⚠️ |
| …requiring `Idempotency-Key` in target | 24 |
| …requiring CAS state transition | 5 |
| Endpoints consolidated / retired | 6 |
| Endpoints with ⚠️ defects | 31 |
| Endpoints cacheable (phase 1) | 24 |
| Endpoints with no documented parameters (contract unverified) | 9 |

### Endpoints requiring a CAS state transition

These five carry the D-1 class of risk and get concurrency tests before code:

1. `POST /inspection:start` — `NOT_STARTED` → `IN_PROGRESS`
2. 🔴 `POST /inspection:complete` — `IN_PROGRESS` → `COMPLETED` (**the D-1 defect**)
3. `POST /estimates/{id}:submit` — `DRAFT` → `SUBMITTED`
4. 🔴 `POST /estimates/{id}:approve` — `SUBMITTED` → `APPROVED`
5. `POST /vehicles/{sn}/status-transitions` — workflow state machine

---

## Open items before phase 0 completes

1. **The OpenAPI export is stale.** Nine endpoints declare no parameters, and `GET /inspection/inspectionSteps` is documented without the `org` the PL/SQL requires. Every contract must be verified against the ORDS module definitions — which were **not** in the provided export. This is an explicit phase-0 deliverable and the reason doc 11 revises phase 0 to 8–10 weeks.

2. **Response schemas are largely absent.** The catalogue above maps requests; response bodies still need capture. Recommended: record real ORDS responses during shadow mode and generate schemas from observed traffic rather than from the export.

3. **The four missing PL/SQL packages** (`xxvps_est_dtls_pkg`, `xxvps_audit_eligibility_pkg`, `xxvps_lars_intg_pkg`, `xxvps_ui_attach_comments_pkg`) own most of phase 4. Those estimates are provisional until the source is available.

---

**See also:** [11 — Deep Defect Analysis](./11-deep-defect-analysis.md) ·
[02 — ADR-002 sequencing](./02-target-architecture.md) ·
[08 — Rollout](./08-testing-rollout.md)
