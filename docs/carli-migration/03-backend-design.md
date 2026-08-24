# 03 — Backend Design: Structure, Execution Flow, Idempotency

> This is the document to know cold. It answers the three questions a senior
> backend interview always reaches: *how is the code organised and why*,
> *what exactly happens when a request arrives*, and *what happens when two of
> them arrive at once*.

---

## 3.1 Module structure

Maven multi-module. The dependency arrows only point inward — `domain` depends
on nothing, which is what makes it unit-testable without Spring.

```
carli-recon/
├── pom.xml                          <- parent, dependencyManagement, versions
│
├── recon-domain/                    ← NO Spring, NO JPA, NO annotations
│   └── src/main/java/com/carvana/carli/domain/
│       ├── inspection/
│       │   ├── Inspection.java              aggregate root
│       │   ├── InspectionDetail.java
│       │   ├── InspectionStep.java
│       │   ├── CompletionState.java         enum: NOT_STARTED|IN_PROGRESS|COMPLETED
│       │   ├── InspectionId.java            value object (no bare Longs)
│       │   └── event/InspectionCompleted.java
│       ├── estimate/
│       │   ├── Estimate.java
│       │   ├── EstimateLine.java
│       │   └── ApprovalPolicy.java          ← dollar thresholds per role
│       ├── vehicle/
│       │   ├── Vehicle.java
│       │   ├── StockNumber.java
│       │   └── VehicleStatus.java           the INSP_PNDG→EST_PNDG state machine
│       ├── shared/
│       │   ├── OrganizationCode.java
│       │   └── DomainException.java
│       └── port/                            ← interfaces the domain needs
│           ├── InspectionRepository.java      (implemented in persistence)
│           ├── VehiclePricingPort.java        (implemented in integration)
│           └── EventPublisher.java            (implemented in messaging)
│
├── recon-application/               ← use cases; owns @Transactional
│   └── .../application/
│       ├── inspection/
│       │   ├── StartInspectionUseCase.java
│       │   ├── SaveInspectionDetailsUseCase.java
│       │   ├── CompleteInspectionUseCase.java     ← the D-1 fix lives here
│       │   └── GetInspectionDetailsQuery.java
│       ├── estimate/
│       │   ├── SubmitEstimateUseCase.java
│       │   └── ApproveEstimateUseCase.java
│       └── common/
│           ├── IdempotencyService.java
│           └── TransactionalOutboxPublisher.java
│
├── recon-persistence/               ← JPA + jOOQ + PL/pgSQL callers
│   └── .../persistence/
│       ├── jpa/
│       │   ├── entity/InspectionHeaderEntity.java   @Version lives here
│       │   ├── entity/OutboxEntity.java
│       │   ├── repository/InspectionJpaRepository.java
│       │   └── mapper/InspectionMapper.java         entity ⇄ domain
│       ├── jooq/
│       │   ├── InspectionTreeQuery.java             the N+1 killer
│       │   └── generated/                           jOOQ codegen output
│       ├── function/
│       │   └── InspectionStepFunctionCaller.java    calls PL/pgSQL
│       ├── adapter/InspectionRepositoryAdapter.java implements domain port
│       └── config/DataSourceConfig.java             read/write routing
│
├── recon-api/                       ← REST layer only
│   └── .../api/
│       ├── v1/
│       │   ├── InspectionController.java
│       │   ├── EstimateController.java
│       │   └── dto/
│       │       ├── request/SaveInspectionRequest.java
│       │       └── response/InspectionDetailsResponse.java
│       ├── filter/
│       │   ├── TraceIdFilter.java
│       │   ├── IdempotencyFilter.java
│       │   └── RateLimitFilter.java
│       ├── error/GlobalExceptionHandler.java        @RestControllerAdvice
│       └── mapper/InspectionApiMapper.java          DTO ⇄ domain
│
├── recon-messaging/                 ← Kafka
│   └── .../messaging/
│       ├── outbox/OutboxRelay.java
│       ├── producer/InspectionEventProducer.java
│       ├── consumer/NotificationCommandConsumer.java
│       └── config/KafkaConfig.java
│
├── recon-integration/               ← external HTTP (replaces UTL_HTTP)
│   └── .../integration/
│       ├── lars/LarsClient.java                     @CircuitBreaker
│       ├── pricing/GcpPricingClient.java
│       └── config/WebClientConfig.java
│
├── recon-security/                  ← Okta
│   └── .../security/
│       ├── SecurityConfig.java
│       ├── OktaJwtAuthenticationConverter.java      groups → authorities
│       └── CurrentUser.java                         replaces the userName header
│
└── recon-bootstrap/                 ← the only module with @SpringBootApplication
    ├── .../CarliReconApplication.java
    └── src/main/resources/
        ├── application.yml
        ├── application-prod.yml
        └── db/migration/            ← Flyway
```

### Why this shape (be ready to defend it)

**Why not one module with packages?** It would work, and for a small team it's
often the right call. The reason to split *here* is that
`recon-domain` having **zero** Spring/JPA dependencies is enforced by the build,
not by discipline. When the compiler stops you from putting `@Entity` on
`Inspection`, the domain stays testable forever. Given we're porting business
rules out of 7,000 lines of PL/SQL and need to characterise them with fast unit
tests, that guarantee is worth the ceremony.

**Why is `@Transactional` in `application`, not `domain` or `api`?**
- Not `api`: the transaction boundary is a business concept, not an HTTP one. Putting it on controllers ties transaction scope to request shape and makes reuse from a Kafka consumer or batch job impossible.
- Not `domain`: the domain must not know a database exists.
- `application` is exactly the use-case boundary — one use case, one transaction. This is also what fixes D-4 (the nine mid-procedure commits).

**Why separate `recon-integration`?** D-3. External calls are physically in a
different module from anything transactional, so "don't call HTTP inside a
transaction" becomes an architectural fact rather than a code-review reminder.

---

## 3.2 End-to-end execution flow

Traced for `POST /api/v1/inspections/{stockNo}/complete` — deliberately, because
this is the endpoint with the D-1 race.

```
 1. Browser
      POST /api/v1/inspections/2001873748/complete?org=PHX-IC
      Authorization: Bearer eyJhbGc...
      Idempotency-Key: 7f3c1e2a-...          (client-generated UUIDv4)
      If-Match: "17"                          (aggregate version)
      Content-Type: application/json
        │
 2. CloudFront → ALB → EKS ingress  (TLS, WAF, coarse rate limit)
        │
 3. ── Servlet filter chain ────────────────────────────────────────────
      3a. TraceIdFilter        generate/propagate traceId → MDC + response hdr
      3b. BearerTokenAuthFilter (Spring Security)
            • fetch JWKS (Caffeine-cached, 24h)
            • verify RS256 signature
            • validate iss, aud, exp, nbf (60s clock skew)
            • groups[] → GrantedAuthority
            • → SecurityContext.  userName header is IGNORED.
      3c. RateLimitFilter      Bucket4j, key = jwt.sub, Redis-backed
      3d. IdempotencyFilter    see §3.5 — may short-circuit with a replay
        │
 4. ── InspectionController.complete() ─────────────────────────────────
      • @PreAuthorize("hasAnyRole('ASSOCIATE','MANAGER','SUPER_USER')")
      • @Valid on the request body (Bean Validation)
      • StockNumber.of(stockNo), OrganizationCode.of(org)  ← parse, don't validate later
      • principal = CurrentUser.from(SecurityContext)
      • delegates to the use case; maps result → 200/409/412
        │
 5. ── CompleteInspectionUseCase.execute()   @Transactional ────────────
      ══ TRANSACTION BEGINS ══
      5a. CAS state transition  (the D-1 fix — §3.4)
            UPDATE ... SET completion_state='IN_PROGRESS'
             WHERE id=? AND completion_state='NOT_STARTED'
          rowsAffected == 0  →  throw DuplicateCompletionException → 409
      5b. Load aggregate (jOOQ single-query tree fetch, §3.3)
      5c. Optimistic-lock check: If-Match version vs aggregate version
            mismatch → OptimisticLockException → 412
      5d. Domain: inspection.complete(user, clock)
            • validates all required steps answered
            • applies the high-hours rule (v5.56)
            • produces InspectionCompleted domain event
      5e. Create estimate from inspection  (estimateFactory.createFrom(...))
      5f. Persist aggregate + estimate
      5g. Transition completion_state → 'COMPLETED', vehicle status → EST_PNDG
      5h. INSERT INTO outbox (InspectionCompleted, EstimateCreated)  ← same tx
      5i. Store idempotency response  (§3.5)
      ══ TRANSACTION COMMITS ══      ← the ONLY commit. Contrast with D-4.
        │
 6. Response 200 { estimateId, status: "EST_PNDG", version: 18 }
      ETag: "18"
        │
 7. ── Asynchronous, after commit ──────────────────────────────────────
      Debezium tails WAL → sees outbox rows → publishes to MSK
        → notification-svc  → SES email to the manager
        → integration-svc   → LARS post (Resilience4j CB, retries, DLQ)
        → analytics sink
```

**The three properties to point at:**

1. **One commit.** Either the whole completion happened or none of it did. D-4 gone.
2. **No network I/O inside the transaction.** LARS and pricing calls are downstream of the outbox. D-3 gone.
3. **Two independent duplicate defences** — the idempotency key (protects against client retries) and the CAS (protects against genuinely concurrent distinct requests). They solve *different* problems; §3.5 explains why you need both.

---

## 3.3 Solving the N+1 problem (preserving the set-based win)

The read path that ADR-001 promised to keep fast. One query, not 400:

```java
// recon-persistence/jooq/InspectionTreeQuery.java
public Optional<Inspection> fetchTree(OrganizationCode org, StockNumber stock) {
    return dsl.select(
            INSPECTION_HEADER.INSPECTION_HDR_ID,
            INSPECTION_HEADER.VERSION,
            INSPECTION_HEADER.COMPLETION_STATE,
            multiset(
                select(INSPECTION_DETAIL.INSPECTION_DETAIL_ID,
                       INSPECTION_DETAIL.INSPECTION_STEP_ID,
                       INSPECTION_DETAIL.INSPEC_RESULT,
                       multiset(
                           select(INSP_OPERATION_DTLS.fields())
                           .from(INSP_OPERATION_DTLS)
                           .where(INSP_OPERATION_DTLS.INSPECTION_DETAIL_ID
                                  .eq(INSPECTION_DETAIL.INSPECTION_DETAIL_ID))
                       ).convertFrom(r -> r.map(Mappers.operation()))
                ).from(INSPECTION_DETAIL)
                 .where(INSPECTION_DETAIL.INSPECTION_HDR_ID
                        .eq(INSPECTION_HEADER.INSPECTION_HDR_ID))
                 .and(INSPECTION_DETAIL.DELETE_FLAG.isDistinctFrom("Y"))   // note: isDistinctFrom, see §4
            ).convertFrom(r -> r.map(Mappers.detail()))
        )
        .from(INSPECTION_HEADER)
        .join(VEHICLE).on(...)
        .where(VEHICLE.STOCK_NUMBER.eq(stock.value()))
          .and(ORGANIZATION.ORGANIZATION_CODE.eq(org.value()))
        .fetchOptional(Mappers.inspection());
}
```

jOOQ `MULTISET` returns the nested collections in **one** round trip with
compile-time type safety. This is the concrete answer to *"doesn't moving logic
out of the database make it slower?"* — no, if you keep the query set-based and
only move the *branching* out.

`isDistinctFrom("Y")` rather than `ne("Y")` is deliberate: in Postgres,
`delete_flag <> 'Y'` is **NULL** (and therefore excludes the row) when the flag
is NULL. Oracle's `NVL(DELETE_FLAG,'N')='N'` included those rows. This one
operator choice preserves the legacy behaviour — exactly the kind of trap in
ADR-004.

---

## 3.4 Concurrency: the D-1 fix

### Compare-and-swap, done correctly

```java
// recon-persistence — the repository method
@Modifying
@Query("""
    UPDATE InspectionHeaderEntity h
       SET h.completionState = :to,
           h.completionLeaseExpiresAt = :leaseExpiry,
           h.completionOwnerToken = :ownerToken
     WHERE h.id = :id
       AND (h.completionState = :from
            OR (h.completionState = 'IN_PROGRESS'
                AND h.completionLeaseExpiresAt < :now))
    """)
int compareAndSwapCompletionState(@Param("id") long id,
                                  @Param("from") CompletionState from,
                                  @Param("to") CompletionState to,
                                  @Param("leaseExpiry") Instant leaseExpiry,
                                  @Param("ownerToken") UUID ownerToken,
                                  @Param("now") Instant now);
```

```java
// recon-application/inspection/CompleteInspectionUseCase.java
@Transactional
public CompleteInspectionResult execute(CompleteInspectionCommand cmd) {

    UUID ownerToken = UUID.randomUUID();
    int claimed = repository.compareAndSwapCompletionState(
            cmd.inspectionId(),
            CompletionState.NOT_STARTED,
            CompletionState.IN_PROGRESS,
            clock.instant().plus(COMPLETION_LEASE),   // 5 minutes
            ownerToken,
            clock.instant());

    // ─────────────────────────────────────────────────────────────
    //  THE FIX.  The legacy code tested `cursor%FOUND` — whether the
    //  header EXISTS — instead of whether THIS statement won the race.
    //  Checking the affected-row count is the entire difference between
    //  a working guard and the one that shipped four times.
    // ─────────────────────────────────────────────────────────────
    if (claimed == 0) {
        throw new DuplicateCompletionException(cmd.inspectionId());   // → HTTP 409
    }
    ...
}
```

**Why this is atomic without any explicit lock.** A single `UPDATE ... WHERE`
in PostgreSQL takes a row-level lock for the duration of the statement. Under
`READ COMMITTED`, when transaction B's update reaches a row A has locked, B
blocks; when A commits, B **re-evaluates its `WHERE` clause against the new
committed row version**. `completion_state` is now `'IN_PROGRESS'`, the
predicate fails, and B matches 0 rows. Exactly one winner, guaranteed by the
engine.

> **Interview depth — a genuinely good follow-up:** *"Oracle behaves the same
> way here, so why did the original fail?"* Because Oracle's re-evaluation was
> never the problem. The `WHERE` clause was always correct; the code simply
> never looked at whether it matched. This is a useful thing to be able to say:
> the bug was not a database-semantics misunderstanding, it was an unchecked
> return value. It survived four fix attempts because each one added more code
> around the guard instead of testing the guard.

### The lease (fixing the stranded-`'I'` problem)

D-1's second defect: if the session died after setting `'I'`, the vehicle was
permanently blocked. The CAS predicate above includes:

```sql
OR (completion_state = 'IN_PROGRESS' AND completion_lease_expires_at < now())
```

so a claim older than 5 minutes is reclaimable. No stranded state, no manual
DBA intervention, no compensating-handler dependency. The `completion_owner_token`
lets a slow original owner detect it lost its lease and abort rather than
double-write.

### Optimistic locking = the existing `If-Match` contract

The VBCS app already sends `If-Match` (§1.2). That maps directly onto JPA
`@Version`, so the API contract is *preserved*, not invented:

```java
@Entity @Table(name = "inspection_header", schema = "carli")
public class InspectionHeaderEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version                       // → ETag; Hibernate increments on flush
    private Long version;
    ...
}
```

```java
// GlobalExceptionHandler
@ExceptionHandler(OptimisticLockingFailureException.class)
ResponseEntity<ProblemDetail> onStaleWrite(OptimisticLockingFailureException e) {
    return ResponseEntity.status(PRECONDITION_FAILED)      // 412
        .body(problem("stale-resource",
              "This record changed since you loaded it. Reload and reapply."));
}
```

This also removes D-5: the client no longer needs to tell us `'NEW'` vs
`'MOD'`, because the server loads the aggregate, diffs it, and uses `version`
to detect staleness. The client sends *desired state*; the server computes the
*delta*.

### Choosing a concurrency strategy — the decision table

| Situation | Mechanism | Why |
|---|---|---|
| Two users edit the same inspection | Optimistic `@Version` → 412 | Conflicts are rare; blocking readers would be worse than occasionally asking a user to reload |
| Two requests complete the same inspection | **CAS + rowcount** | The winner must be decided server-side without user involvement; a 412 asking them to retry would be wrong — the work is already done |
| Two pods run the nightly sublet report | **ShedLock** (DB-backed lock) | Cross-process mutual exclusion for a scheduled job |
| Queue-style claim of pending work | `SELECT ... FOR UPDATE SKIP LOCKED` | Multiple workers, no contention, no double-processing |
| Financial approval balance check | Pessimistic `SELECT ... FOR UPDATE` | Correctness dominates; conflicts must block, not fail |

Being able to give *this table* rather than "we use optimistic locking" is the
difference between a mid-level and a senior answer.

---

## 3.5 Idempotency

### Why two layers are necessary

They defend against different failures, and conflating them is a common
interview trap:

| Layer | Defends against | Example |
|---|---|---|
| **Idempotency key** | The *same logical request* arriving twice | User double-clicks; network timeout then client retry; Kafka redelivery |
| **CAS on state** | *Different* requests trying the same transition | Two different users click Complete at the same instant, with different keys |

An idempotency key alone would not have fixed D-1 — the two racing requests had
different keys and were genuinely distinct. A CAS alone would return 409 to a
client that merely retried after a timeout, when it should have returned the
original 200. You need both.

### The table

```sql
CREATE TABLE carli.idempotency_record (
    idempotency_key   uuid        NOT NULL,
    endpoint          text        NOT NULL,
    user_subject      text        NOT NULL,
    request_hash      text        NOT NULL,       -- SHA-256 of canonical body+params
    state             text        NOT NULL,       -- IN_PROGRESS | COMPLETED
    response_status   int,
    response_body     jsonb,
    created_at        timestamptz NOT NULL DEFAULT now(),
    expires_at        timestamptz NOT NULL,
    PRIMARY KEY (idempotency_key, endpoint)
);
CREATE INDEX ix_idem_expiry ON carli.idempotency_record (expires_at);
```

Scoping the key by `endpoint` (not globally) means a client may reuse a request
id across different operations of the same user action without false conflicts.
`user_subject` is recorded so one user cannot replay another's response.

### The algorithm

```java
// recon-application/common/IdempotencyService.java
public <T> IdempotentOutcome<T> execute(IdempotencyContext ctx, Supplier<T> work) {

    // 1. Claim the key. INSERT ... ON CONFLICT DO NOTHING is atomic:
    //    exactly one caller gets a row back.
    boolean claimed = repo.tryClaim(
            ctx.key(), ctx.endpoint(), ctx.userSubject(),
            ctx.requestHash(), clock.instant().plus(TTL));

    if (!claimed) {
        IdempotencyRecord existing = repo.find(ctx.key(), ctx.endpoint())
                                         .orElseThrow();

        // 2. Same key, different payload → client bug. Never guess.
        if (!existing.requestHash().equals(ctx.requestHash())) {
            throw new IdempotencyKeyReuseException();          // 422
        }
        // 3. Someone is mid-flight. Tell the client to wait.
        if (existing.state() == IN_PROGRESS) {
            throw new RequestInProgressException();            // 409 + Retry-After
        }
        // 4. Completed → replay the ORIGINAL response verbatim.
        return IdempotentOutcome.replayed(
                existing.responseStatus(), existing.responseBody());
    }

    T result = work.get();                       // same transaction as the claim
    repo.complete(ctx.key(), ctx.endpoint(), 200, toJson(result));
    return IdempotentOutcome.executed(result);
}
```

### The subtle part: transaction scoping

The idempotency record and the business work must commit **together**. If they
were separate transactions:

- Record commits first, work fails → key permanently marked done, the operation never happened, and every retry replays a success that didn't occur.
- Work commits first, record fails → retry re-executes the work. Duplicate.

So `IdempotencyService.execute` runs *inside* the use case's transaction, and
the stored response is written before commit. One consequence to be honest
about: if the transaction rolls back, the claim disappears too, so a retry
re-executes — which is correct (the work didn't happen) but means the key is not
a record of *attempts*, only of *outcomes*. That's the right trade-off; the
alternative (`REQUIRES_NEW` for the claim) leaks in-progress rows on rollback
and needs the lease/reaper machinery anyway.

**Cleanup.** A daily job deletes `expires_at < now()`; TTL 24h. Left unattended
this table becomes one of the largest in the database.

### Which endpoints require a key

| Endpoint class | Idempotency-Key | Reason |
|---|---|---|
| `POST /inspections/{id}/complete` | **required** | Creates an estimate; D-1's exact failure |
| `POST /estimates/{id}/submit`, `/approve` | **required** | Financial effect |
| `POST /inspections/{id}/details` (save) | optional | Naturally idempotent — full-state replace with `@Version` guard |
| All `GET` | n/a | Idempotent by HTTP semantics |
| `PUT /userpref` | optional | Full replace |

Missing key on a required endpoint → **400**, not a silent pass. Fail closed.

### Idempotent Kafka consumers

The outbox gives at-least-once delivery, so consumers must dedupe. Otherwise a
rebalance re-delivers `InspectionCompleted` and the manager gets the same email
twice:

```sql
CREATE TABLE carli.processed_event (
    consumer_group text        NOT NULL,
    event_id       uuid        NOT NULL,
    processed_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer_group, event_id)
);
```

```java
@KafkaListener(topics = "carli.inspection.events.v1", groupId = "notification-svc")
@Transactional
public void onInspectionCompleted(InspectionCompletedEvent e, Acknowledgment ack) {
    if (!processedEventRepo.tryMark("notification-svc", e.eventId())) {
        ack.acknowledge();               // already handled; drop silently
        return;
    }
    notificationService.sendCompletionEmail(e);
    ack.acknowledge();
}
```

> **Interview follow-up you should pre-empt:** *"The email send isn't
> transactional with the dedupe row — what if the send succeeds and the commit
> fails?"* Correct, and unavoidable: SES is an external system with no
> distributed transaction. The honest answer is that we choose **at-most-once
> for the side effect** by marking first, accepting that a crash in that window
> loses one email, because a duplicate financial-approval notification is worse
> than a missing one. If the opposite were true — say for an audit trail — mark
> *after* and accept duplicates. Knowing which failure you prefer, and saying so
> deliberately, is the answer.

---

## 3.6 Transaction rules

Codified, because D-4 shows what happens without them:

1. **One use case = one transaction.** Opened in `application`, nowhere else.
2. **No network I/O inside a transaction.** Enforced by module boundaries (§3.1)
   and an ArchUnit test that fails the build if `recon-integration` is called
   from a `@Transactional` method.
3. **Reads are `@Transactional(readOnly = true)`** — routes to a read replica
   and lets Hibernate skip dirty-checking.
4. **Never `@Transactional` on a `public` method called from within the same
   class.** Spring's proxy is bypassed on self-invocation and the annotation
   silently does nothing — a classic and very commonly asked failure mode.
5. **Default isolation `READ COMMITTED`.** We do not raise it. Where we need
   stronger guarantees we use explicit CAS/locking, because `SERIALIZABLE` in
   Postgres means serialization failures under load and every caller needs
   retry logic. Targeted locking is cheaper than blanket isolation.
6. **`@Transactional` rolls back on `RuntimeException` only** by default.
   Checked exceptions do **not** trigger rollback unless you say
   `rollbackFor = Exception.class`. All our domain exceptions extend
   `RuntimeException` for this reason.

---

## 3.7 Resilience for external calls

Replaces the raw `UTL_HTTP` of D-3:

```java
@Component
public class LarsClient implements LarsPort {

    @CircuitBreaker(name = "lars", fallbackMethod = "queueForRetry")
    @Retry(name = "lars")                       // 3 attempts, exponential + jitter
    @Bulkhead(name = "lars", type = SEMAPHORE)  // cap concurrent calls
    @TimeLimiter(name = "lars")                 // 2s
    public CompletableFuture<LarsResponse> postEstimate(LarsRequest req) {
        return webClient.post().uri("/estimates")
                .bodyValue(req).retrieve()
                .bodyToMono(LarsResponse.class)
                .toFuture();
    }

    private CompletableFuture<LarsResponse> queueForRetry(LarsRequest req, Throwable t) {
        deadLetterRepo.save(req, t);            // never lose the intent
        return CompletableFuture.completedFuture(LarsResponse.deferred());
    }
}
```

Retries carry the **same idempotency key** to the partner where supported, so
our retry doesn't create their duplicate. Jitter is not optional — synchronised
retries across pods are how a partner's brief blip becomes their outage.

---

**Next:** [04 — Data Layer: Postgres, Flyway, PL/pgSQL, migration mechanics](./04-data-layer.md)
