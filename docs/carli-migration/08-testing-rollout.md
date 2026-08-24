# 08 — Testing, Observability & Rollout

---

## 8.1 The testing problem, stated honestly

The single hardest fact of this migration: **the specification is 7,226 lines of
PL/SQL and nobody has read all of it.** Ninety changelog entries encode rules
that exist nowhere else. Ordinary unit testing does not help, because you cannot
write a test for a rule you don't know exists.

So the test strategy is built around *discovering* behaviour, not just verifying
it.

```
                    ▲  fewer, slower, higher confidence
   ┌────────────────┴─────────────────┐
   │  Shadow / differential testing   │  ← the primary safety net
   │  (production traffic, both impls)│
   ├──────────────────────────────────┤
   │  E2E (Playwright)                │  critical journeys only
   ├──────────────────────────────────┤
   │  Contract tests (Spring Cloud    │  API compatibility
   │  Contract / Pact)                │
   ├──────────────────────────────────┤
   │  Integration (Testcontainers:    │  repository, PL/pgSQL, Kafka
   │  Postgres + Kafka + Redis)       │
   ├──────────────────────────────────┤
   │  Unit (domain, no Spring)        │  fast, numerous
   └──────────────────────────────────┘
                    ▼  more, faster
```

---

## 8.2 Shadow testing — the primary mitigation for R1

For every migrated endpoint, run both implementations against real production
traffic and diff the responses. This is the only technique that finds rules
nobody documented.

```
                    ┌──────────────────────────────┐
   Request ────────►│  Routing facade              │
                    │                              │
                    │   ├──► ORDS ──► response ────┼──► returned to user
                    │   │                          │      (authoritative)
                    │   └──► Spring (async, shadow)│
                    │            │                 │
                    │            ▼                 │
                    │      DiffRecorder ───────────┼──► S3 + metrics
                    └──────────────────────────────┘
```

Rules that make this work in practice:

- **The shadow call must never affect the response.** Fire-and-forget, separate
  thread pool, hard timeout. A shadow failure is a metric, never a user error.
- **Writes shadow against a copy.** For mutating endpoints, the shadow path
  writes to Postgres (kept in sync by CDC) while ORDS writes Oracle — then
  reconcile the resulting *state*, not just the response body.
- **Normalize before diffing.** Timestamps, generated IDs and JSON key order
  will differ legitimately. A comparator with per-field rules; anything not
  explicitly excused counts as a diff.
- **Promote on evidence:** 7 consecutive days at 100% shadow traffic with zero
  unexplained diffs before an endpoint is flipped.

```java
@Component
public class ShadowComparator {
    public void compare(String endpoint, JsonNode legacy, JsonNode candidate) {
        var diffs = JsonDiff.asJson(normalize(legacy), normalize(candidate));
        if (!diffs.isEmpty()) {
            meterRegistry.counter("shadow.diff", "endpoint", endpoint).increment();
            diffStore.record(endpoint, legacy, candidate, diffs);   // S3, sampled
        } else {
            meterRegistry.counter("shadow.match", "endpoint", endpoint).increment();
        }
    }
}
```

Every diff is triaged into exactly one of: *a bug in the new code*, *an
undocumented rule we just discovered* (→ becomes a characterisation test), or
*a legacy bug we are deliberately not reproducing* (→ documented decision, with
product sign-off). The third category is important and is where D-1 lives: we
are **not** reproducing the duplicate-estimate behaviour.

---

## 8.3 Test layers

### Unit — domain, no Spring

```java
class InspectionTest {
    @Test
    void cannotCompleteWithUnansweredRequiredSteps() {
        var inspection = InspectionFixture.withSteps(
            step(1, ANSWERED), step(2, REQUIRED_UNANSWERED));

        assertThatThrownBy(() -> inspection.complete(USER, FIXED_CLOCK))
            .isInstanceOf(IncompleteInspectionException.class)
            .hasMessageContaining("step 2");
    }
}
```

Milliseconds, no container, no context. This is the payoff for keeping
`recon-domain` free of framework annotations (§3.1) — and it is exactly the
testing that is impossible against the current PL/SQL.

### Integration — Testcontainers

```java
@SpringBootTest
@Testcontainers
class CompleteInspectionUseCaseIT {

    @Container static PostgreSQLContainer<?> pg =
        new PostgreSQLContainer<>("postgres:16").withReuse(true);
    @Container static KafkaContainer kafka = new KafkaContainer(...);

    @Test
    void concurrentCompletion_onlyOneSucceeds() throws Exception {
        long id = fixture.anInspectionReadyToComplete();

        // 20 threads, released simultaneously — the D-1 scenario
        var barrier = new CyclicBarrier(20);
        var results = IntStream.range(0, 20).parallel().mapToObj(i -> {
            barrier.await();
            return catchThrowable(() -> useCase.execute(command(id, UUID.randomUUID())));
        }).toList();

        assertThat(results).filteredOn(Objects::isNull).hasSize(1);          // one winner
        assertThat(results).filteredOn(DuplicateCompletionException.class::isInstance)
                           .hasSize(19);                                     // 19 rejected
        assertThat(estimateRepo.countByInspectionId(id)).isEqualTo(1);       // ONE estimate
    }

    @Test
    void sameIdempotencyKeyTwice_replaysOriginalResponse() {
        UUID key = UUID.randomUUID();
        var first  = useCase.execute(command(id, key));
        var second = useCase.execute(command(id, key));

        assertThat(second.wasReplayed()).isTrue();
        assertThat(second.estimateId()).isEqualTo(first.estimateId());
        assertThat(estimateRepo.countByInspectionId(id)).isEqualTo(1);
    }
}
```

> **That first test is the one to write before any production code.** It fails
> against a faithful port of the legacy logic and passes against the CAS
> implementation. It is the executable statement of what the migration is for,
> and — not incidentally — a very good thing to be able to describe in an
> interview: *"the first test I wrote reproduced the bug that four previous
> fixes had missed."*

`withReuse(true)` keeps the container alive across runs — the difference
between a 4-second and a 40-second feedback loop, which decides whether people
actually run the tests.

### PL/pgSQL — pgTAP

Covered in §4.3. The point: database functions run in the same CI pipeline and
gate the same merge as Java code. This neutralises the strongest objection to
ADR-001's hybrid choice.

### Contract tests

The React client is generated from the backend's OpenAPI spec, so drift is
caught at compile time on the frontend. On the backend, a contract test asserts
the *migrated* endpoint remains compatible with the **ORDS** contract during
strangler-fig — the old VBCS UI may still be calling it:

```java
@Test
void migratedEndpointHonoursLegacyOrdsContract() {
    // legacy shape: { "items": [...], "hasMore": bool, "count": n }
    mockMvc.perform(get("/api/v1/master-data/operations?org=PHX-IC").with(jwt()))
           .andExpect(jsonPath("$.items").isArray())
           .andExpect(jsonPath("$.hasMore").isBoolean())
           .andExpect(jsonPath("$.count").isNumber());
}
```

### Performance tests, gated in CI

R3 is "latency regression from adding an app tier". Make it a build failure, not
a discovery:

```javascript
// k6
export const options = {
  scenarios: { steady: { executor: 'constant-arrival-rate', rate: 200,
                         duration: '5m', preAllocatedVUs: 50 } },
  thresholds: {
    'http_req_duration{endpoint:getInspection}':  ['p(95)<300', 'p(99)<800'],
    'http_req_duration{endpoint:completeInspection}': ['p(95)<500'],
    'http_req_failed': ['rate<0.001'],
  },
};
```

Baselined against the *current ORDS* p95/p99 so "no worse than today" is
measurable rather than asserted.

---

## 8.4 Observability

Replaces `xxvps_log_pkg` (73 call sites, D-9) with something correlated and
queryable.

| Signal | Tool | Key content |
|---|---|---|
| Metrics | Micrometer → Prometheus → Grafana | RED per endpoint; pool saturation; cache hit ratio; consumer lag; **outbox age**; **shadow diff rate** |
| Traces | OpenTelemetry → X-Ray/Tempo | HTTP → service → SQL → Kafka → consumer, one trace |
| Logs | Logback JSON → CloudWatch/OpenSearch | `traceId`, `spanId`, `userSubject`, `org`, `stockNumber` in MDC |
| Errors | Sentry | Grouped, released-tagged |

```java
// TraceIdFilter — every log line correlates, across the async boundary
MDC.put("traceId", span.getSpanContext().getTraceId());
MDC.put("userSubject", currentUser.subject());
MDC.put("org", org);
MDC.put("stockNumber", stockNo);
```

The `stockNumber` in MDC is a small decision with outsized operational value:
"show me everything that happened to vehicle 2001873748" becomes one query
spanning HTTP requests, SQL, Kafka events and the email send — a question that
is essentially unanswerable in the current system.

### Domain-level alarms

Generic infrastructure alarms are table stakes. These are the ones that matter
here:

| Alarm | Threshold | Why |
|---|---|---|
| **Duplicate estimates created** | `> 0` in 5m | D-1's actual business symptom. Alarm on the *outcome*, not the mechanism — if the CAS ever regresses, this fires regardless of cause. |
| Outbox age | oldest unpublished > 60s | CDC pipeline stalled; events silently not flowing |
| Consumer lag | > 10,000 or rising 10m | Consumers falling behind |
| DLQ depth | `> 0` | Something is unprocessable |
| Shadow diff rate | > 0.1% | New implementation diverging |
| Stale completion leases | > 10 | Lease reaper failing, or something crashing mid-completion |
| Replica lag | > 1s | Read-your-own-writes risk (§4.5) |
| 412 rate spike | 3× baseline | Concurrency conflicts — possible UI bug |

---

## 8.5 Rollout mechanics

### Per-endpoint promotion

```
Build → Deploy (dark) → Shadow 7d → Canary 1% → 5% → 25% → 50% → 100% → Soak 14d → Legacy off
                            │           │                                    │
                            └───────────┴──── auto-rollback on SLO breach ───┘
```

Traffic split at the routing facade, per endpoint, by header or weight.

**Auto-rollback triggers** (any one, evaluated over 5 minutes):
- error rate > 1% or 3× the ORDS baseline
- p99 > 2× baseline
- shadow diff rate > 0.1%
- any duplicate-estimate alarm

Rollback is a routing-table change — seconds, no deploy. That property is
the entire reason ADR-002 chose strangler fig, and it is what makes the
aggressive canary schedule defensible.

### `complete-inspection` gets special handling

It is D-1, it creates financial records, and it is the highest-risk endpoint in
the system. Its rollout is deliberately slower than everything else:

1. Shadow for **14** days (not 7), with state-level reconciliation, not just response diffing.
2. Canary starts at **one organization** (a single site), not a traffic percentage — so the blast radius is one physical location whose ops team is briefed and reachable.
3. A dedicated dashboard: estimates created per inspection completed (must be exactly 1.00), 409 rate, lease reclaim count.
4. Explicit go/no-go with the operations team before each expansion.

### Deployment

- **Rolling update** for the API (stateless, N+1 capacity, `maxSurge: 1`, `maxUnavailable: 0`).
- **Blue/green considered and rejected** for the app tier: double the cluster cost for a workload that is already safely rolling, and it does not solve the schema problem — which is handled by expand/contract (§4.4) regardless.
- Flyway as a pre-deploy Job (§4.4).
- Readiness probe checks database *and* migration state; liveness deliberately does **not** check dependencies — a Redis outage must not restart every pod, which turns a degradation into an outage.

```yaml
readinessProbe:  { httpGet: { path: /actuator/health/readiness }, periodSeconds: 5 }
livenessProbe:   { httpGet: { path: /actuator/health/liveness  }, periodSeconds: 10 }
```

### Decommissioning

An endpoint is not migrated until the old one is *gone*:

1. 30 days at 100% on Spring with zero rollbacks.
2. ORDS module set to return 410 Gone for 14 days (catches forgotten callers — there is always one).
3. Delete the ORDS module; archive the PL/SQL to the repo for reference.
4. Oracle to read-only after the final endpoint; retain 90 days; then archive per data-retention policy.

Step 2 matters more than it looks. Deleting the module outright turns a
forgotten integration into a confusing 404; a deliberate 410 with a logged
caller identity turns it into a name and a phone number.

---

## 8.6 Team and sequencing

| Phase | Duration | Focus |
|---|---|---|
| 0 — Foundation | 6–8 wks | Infra, CI/CD, routing facade, CDC, Okta shadow, observability |
| 1 — Master data | 4 wks | Proves the stack end-to-end; delivers the D-7 cache win |
| 2 — Inspection reads | 6 wks | Complex read model; jOOQ tree fetch |
| 3 — Inspection writes | 10 wks | **The risky one.** D-1, D-2, idempotency, outbox |
| 4 — Estimate/approval | 10 wks | Financial logic, approval limits |
| 5 — Remaining domains | 16 wks | Issues, parts, comments, panels, diagnostics |
| 6 — Decommission | 6 wks | 410 period, Oracle read-only, archive |

Roughly 14–15 months for a team of ~6 (3 backend, 2 frontend, 1 platform/DBA)
plus product and QA. Phases overlap; phase 3 does not start until phase 2 has
soaked.

**The staffing decision worth stating:** pair the PL/SQL authors with the Java
developers on the modules they wrote. The changelog names who wrote what across
five years. That knowledge is the scarcest asset in this migration, and treating
those engineers as legacy-system maintainers rather than as the domain experts
they are is the fastest way to lose it.

---

**Next:** [09 — Interview Question Bank](./09-interview-question-bank.md)
