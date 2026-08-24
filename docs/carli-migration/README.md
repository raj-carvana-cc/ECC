# Carli Recon — Migration Plan
### VBCS + ORDS + Oracle ATP → React + Spring Boot + PostgreSQL on AWS

> A production-grade migration plan for the vehicle reconditioning workflow
> system, derived from analysis of the actual artifacts rather than from a
> generic modernisation template.
>
> Written so that **every decision can be defended under questioning** — each
> one states the options considered, the choice, the reasoning, and what was
> given up.

---

## Start here

| # | Document | What it covers |
|---|---|---|
| **01** | [Current State Analysis](./01-current-state-analysis.md) | What the system does, its API surface, and a **9-defect catalogue** with line-number citations. Read first — every later decision responds to something here. |
| **02** | [Target Architecture & Decision Log](./02-target-architecture.md) | 8 ADRs: logic placement, cutover strategy, data sync, schema, eventing, identity, caching, migrations. |
| **03** | [Backend Design](./03-backend-design.md) | Module structure, request-to-response execution trace, **concurrency and idempotency** design. The core document. |
| **04** | [Data Layer](./04-data-layer.md) | Postgres schema, Oracle→PG semantic traps, PL/pgSQL policy, Flyway, connection pooling, CDC. |
| **05** | [Security & Okta](./05-security-okta.md) | OAuth2/OIDC flow, JWT validation, role mapping, secrets, shadow-auth transition. |
| **06** | [Caching, Kafka & Async](./06-caching-kafka-async.md) | Two-level cache, invalidation, outbox pattern, partitioning, DLQ, email notifications. |
| **07** | [Frontend (React)](./07-frontend-react.md) | Fragment→feature mapping, data flow, the three backend contracts the UI must honour. Deliberately abstract. |
| **08** | [Testing & Rollout](./08-testing-rollout.md) | Shadow/differential testing, test layers, observability, canary and decommissioning. |
| **09** | [Interview Question Bank](./09-interview-question-bank.md) | ~70 questions with model answers across 13 areas, plus a 60-second architecture summary. |

---

## The system in one paragraph

Carli manages vehicle reconditioning at Carvana — inspection, estimate,
approval, parts, build, QC — across multiple sites. Today: an Oracle VBCS front
end (22 fragments, 48 action chains) calls **83 ORDS endpoints**, which are thin
declarative wrappers over PL/SQL packages in an Oracle ATP database. All
business logic lives in the database; the inspection package alone is **7,226
lines** with **90 versioned changelog entries** spanning 2021–2026.

---

## The finding that shapes the plan

While reading `complete_inspection`, a race condition surfaced that had been
patched **four times over 13 months** (v5.51, v5.53, v5.53a, v5.54) and never
fixed.

The code intends a compare-and-swap — flip a flag from `'N'` to `'I'`, and only
the winner proceeds:

```sql
if GET_INSP_HDR_ID%found then                        -- ← tests the CURSOR
    UPDATE xxvps_insp_hdr SET INSPECTION_COMPLETE_FLAG='I'
     WHERE INSPECTION_COMPLETE_FLAG='N' AND ...;     -- ← predicate is correct
    commit;
    v_insp_comp_flag := 'Y';                         -- ← set for BOTH racers
```

The `WHERE` clause is right. The bug is the `IF`: it tests whether the *cursor*
found a header, not whether the *update* won. Both racers find the header, both
proceed, both create an estimate — the exact reported symptom, *"Inspection
complete sometimes creating multiple estimates."* `SQL%ROWCOUNT` is used 11
times elsewhere in the same package, so the idiom was known; it is simply absent
where a race depended on it.

Two further defects sit on top: the `COMMIT` lands *before* the work completes,
so a session death strands the flag and permanently blocks that vehicle; and the
compensating handler resets the flag using a variable that is true for **both**
racers, so a losing request that errors releases the winner's claim mid-flight.

**This single defect drives four decisions:** CAS-with-rowcount transitions,
lease-based recovery, an idempotency-key layer, and the transactional outbox.
See [ADR-001…008](./02-target-architecture.md) and
[§3.4–3.5](./03-backend-design.md).

---

## Decisions at a glance

| Decision | Choice | Primary driver | Cost accepted |
|---|---|---|---|
| Logic placement | Java-first, selective PL/pgSQL under a written rule | Testability without losing set-based performance | Two languages |
| Cutover | Strangler fig, endpoint by endpoint | Five years of undocumented business rules | 6–9 months of dual-run |
| Data sync | Log-based CDC | Dual-write cannot be made atomic | Connector operations |
| Schema | `landing` (CDC target) + `carli` (real model) | Decouples "stay in sync" from "design it properly" | A transform layer |
| Eventing | Transactional outbox → Kafka | Dual-write to a broker is unsolvable | Eventual consistency for async effects |
| Identity | Okta OIDC + PKCE + BFF | `userName` header is unauthenticated | Extra hop, stateful sessions |
| Caching | Caffeine + Redis, reference data only | One endpoint was perf-tuned 3× | Staleness on master data |
| Migrations | Flyway job; `R__` for functions | Safe rollouts; functions as source code | Extra pipeline stage |

---

## Persistence: the direct answer

You asked whether to use Hibernate. **Use all three, chosen per access pattern:**

- **Spring Data JPA / Hibernate** — writes to aggregates, simple CRUD. Provides `@Version`, which implements the `If-Match`/ETag contract the VBCS client *already* sends. Set `open-in-view=false`.
- **jOOQ** — complex reads, reporting, window functions. The nested inspection tree fetch uses `MULTISET` to do in **one** query what naive lazy loading would do in ~400.
- **JdbcClient** — invoking PL/pgSQL functions.

> **The rule:** *ORM for writing object graphs, SQL for reading result sets.*
> Most ORM pain comes from using it for the second.

---

## Timeline

| Phase | Duration | Focus |
|---|---|---|
| 0 — Foundation | 6–8 wks | Infra, CI/CD, routing facade, CDC, Okta shadow, observability |
| 1 — Master data | 4 wks | Proves the stack end-to-end; delivers the caching win |
| 2 — Inspection reads | 6 wks | Complex read model |
| 3 — Inspection writes | 10 wks | **Highest risk** — the race, idempotency, outbox |
| 4 — Estimate/approval | 10 wks | Financial logic |
| 5 — Remaining domains | 16 wks | Issues, parts, comments, panels, diagnostics |
| 6 — Decommission | 6 wks | 410 period, Oracle read-only, archive |

≈14–15 months for ~6 engineers (3 backend, 2 frontend, 1 platform/DBA).

---

## Two items needing action independent of the migration

1. **Rotate the credential at `xxvps_ui_inspection_pkg.plb:193`.** An
   `Authorization` value is present in source (commented out, replaced by a
   lookup in v5.30) and therefore in version-control history. Treat as
   compromised. — [§1.3 D-3](./01-current-state-analysis.md)

2. **Validate Debezium/LogMiner support on your Oracle ATP tier in week one.**
   The entire sync strategy depends on it, and it is a one-day question. If
   unsupported, the fallbacks are GoldenGate or a watermark poller — the latter
   being viable here only because the schema uses soft deletes throughout. This
   is the largest schedule risk in the plan. — [§4.6](./04-data-layer.md)

---

## Scope note

The frontend documents are intentionally lighter than the backend ones, per the
brief. [Doc 07](./07-frontend-react.md) gives the mapping model, the data-flow
contract, and the migration sequencing — enough to plan and estimate — without a
component-by-component specification.

Two things could not be derived from the artifacts provided and are flagged
rather than assumed: production traffic volumes and concurrency levels (the SLO
targets in [§8](./08-testing-rollout.md) are stated as *baseline against current
ORDS latency* for this reason), and the full set of PL/SQL packages — this
analysis covers `XXVPS_UI_INSPECTION_PKG` and `xx_email_sublet_ops` in depth,
while `xxvps_est_dtls_pkg`, `xxvps_audit_eligibility_pkg`,
`xxvps_lars_intg_pkg` and `xxvps_ui_attach_comments_pkg` are referenced but were
not supplied. The estimate/approval phase should be re-scoped once those are
available.
