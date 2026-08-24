# 06 — Caching, Kafka & Async Processing

---

## Part A — Caching

### 6.1 What to cache, and the rule behind it

The rule, stated once, because it is what an interviewer is actually testing:

> **Cache reference data — slow-changing, shared, and not authoritative for a
> write decision. Never cache transactional state that a write decision reads.**

Applied:

| Data | Cache | TTL | Invalidation | Reasoning |
|---|---|---|---|---|
| Inspection step master (D-7) | L1 + L2 | 1h | Kafka `MasterDataChanged` | Changes monthly, read on every inspection load. Three prior perf fixes prove the cost. |
| Lookup values, work areas, operations, resources, part types | L1 + L2 | 1h | event | Same profile |
| Organization config (timezone, approval limits) | L1 | 15m | event | Tiny, extremely hot |
| Okta JWKS | L1 | 24h | on `kid` miss | Avoids an Okta call per request |
| User → roles/orgs | L2 | 5m | on logout | Tolerable staleness; bounded by token lifetime anyway |
| Parts catalog search results | L2 | 10m | TTL only | Read-heavy, staleness acceptable |
| **Inspection state / `completion_state`** | **never** | — | — | This is what D-1 races on. A cache here would reintroduce the bug we are fixing. |
| **Estimate totals, approval status** | **never** | — | — | Financial; requires read-your-own-writes |
| **Vehicle status** | **never** | — | — | Drives workflow branching |

Being able to name the **never** list, and explain *why* using
`INSPECTION_COMPLETE_FLAG` as the example, is a stronger answer than describing
Redis data structures.

### 6.2 Two-level topology

```
Request ──► L1: Caffeine (in-process, heap)
              │ hit  → ~100 ns, zero network
              │ miss ↓
            L2: ElastiCache Redis (shared, cluster mode)
              │ hit  → ~1 ms
              │ miss ↓
            PL/pgSQL function / jOOQ query   → 10–200 ms
```

L1 exists because a Redis round trip is ~1ms and master data is read many times
per request; L2 exists so a cold pod doesn't stampede the database and so
invalidation is shared.

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration base = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofHours(1))
            .disableCachingNullValues()                   // see §6.4 on null caching
            .computePrefixWith(name -> "carli:v1:" + name + ":")
            .serializeValuesWith(SerializationPair.fromSerializer(
                 new GenericJackson2JsonRedisSerializer()));

        return new TwoLevelCacheManager(
            Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(5))  // L1 TTL < L2 TTL, always
                .recordStats()
                .build(),
            RedisCacheManager.builder(factory).cacheDefaults(base).build());
    }
}
```

**L1 TTL must be shorter than L2 TTL.** Otherwise a pod can serve data that
outlives the shared entry, and different pods disagree for longer than the
invalidation window.

**`carli:v1:` prefix** — bumping `v1`→`v2` invalidates everything at once
without `KEYS`/`FLUSHDB`. Never run `KEYS` against production Redis; it is O(N)
and blocks the single-threaded server.

### 6.3 Invalidation

TTL alone means up to an hour of staleness after a master-data edit. Event-driven
invalidation closes the gap:

```java
@KafkaListener(topics = "carli.masterdata.events.v1", groupId = "cache-invalidator-${POD_ID}")
public void onMasterDataChanged(MasterDataChangedEvent e) {
    // every pod is its own consumer group → all pods receive it → all L1s clear
    caffeine.invalidate(e.cacheKey());
    redisTemplate.delete("carli:v1:" + e.cacheName() + ":" + e.cacheKey());
}
```

The `${POD_ID}` suffix is the important detail: with a **shared** group only one
pod would get the message and the other pods' L1 caches would stay stale. Each
pod needs its own group so the topic behaves as broadcast.

### 6.4 Failure modes to design for

**Cache stampede (thundering herd).** A hot key expires; 500 concurrent
requests miss simultaneously and all hit the database.

```java
public List<InspectionStep> getSteps(String org, String source) {
    String key = "steps:" + org + ":" + source;
    var cached = cache.get(key);
    if (cached != null) return cached;

    RLock lock = redisson.getLock("lock:" + key);
    if (lock.tryLock(0, 5, SECONDS)) {           // exactly one loader
        try {
            var fresh = functionCaller.getSteps(org, source);
            cache.put(key, fresh);
            return fresh;
        } finally { lock.unlock(); }
    }
    // everyone else: brief wait, then re-read; fall back to source if still cold
    return awaitOrLoad(key, () -> functionCaller.getSteps(org, source));
}
```

Alternative worth mentioning: **probabilistic early expiration** — refresh with
probability rising as TTL approaches, spreading refreshes over time with no lock.
Cheaper, but non-deterministic; the lock is easier to reason about here.

**Cache penetration.** Repeated requests for a key that doesn't exist bypass the
cache every time (a cheap DoS). Mitigation: cache the negative result with a
short TTL (30s). Note this contradicts `disableCachingNullValues()` above — so
negative caching is applied selectively via a sentinel value on the endpoints
that take user-supplied identifiers, not globally.

**Redis is down.** The cache is an optimisation, never a dependency:

```java
@Bean
public CacheErrorHandler cacheErrorHandler() {
    return new CacheErrorHandler() {
        @Override public void handleCacheGetError(RuntimeException e, Cache c, Object k) {
            meterRegistry.counter("cache.error", "cache", c.getName()).increment();
            log.warn("Cache unavailable, falling through to source", e);
            // swallow → treated as a miss → source of truth is queried
        }
        // put/evict/clear: same
    };
}
```

Plus a circuit breaker so a dead Redis isn't dialled on every request. **Test
this**: a chaos test that blackholes Redis and asserts the API still serves
correct results with degraded latency.

**Eviction policy.** `maxmemory-policy allkeys-lru` for a pure cache. Never
`noeviction` (writes start failing) and never store anything in this instance
that isn't reconstructible — if you need durable state, use a separate instance
with a different policy. Sessions from the BFF (§5.2) therefore live in a
**separate** Redis, not the cache cluster.

---

## Part B — Kafka & Async

### 6.5 Why the outbox pattern (the core insight)

Restating ADR-005 because this is the highest-value thing in the document.

`complete_inspection` must, atomically: transition the inspection, create the
estimate, and tell the world. The naive implementation:

```java
@Transactional
public void complete(...) {
    inspection.complete();
    estimateRepo.save(estimate);
    kafkaTemplate.send("inspection.events", event);   // ← WRONG
}
```

This is the **dual-write problem**. The database transaction and the Kafka
publish are two independent systems with no shared commit:

| Failure | Result |
|---|---|
| Publish succeeds, commit fails | An event announcing something that never happened. Downstream creates work orders for an estimate that doesn't exist. |
| Commit succeeds, publish fails | The estimate exists, nobody is notified. The manager never approves it, the vehicle stalls. |

There is no ordering of the two calls that fixes it, and no amount of
try/catch either — the failure window is between them. XA/2PC would work in
theory and is operationally unacceptable in practice (blocking coordinator,
poor Kafka support).

**The outbox makes the event part of the transaction:**

```sql
CREATE TABLE carli.outbox (
    id             uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type text        NOT NULL,        -- 'Inspection'
    aggregate_id   text        NOT NULL,        -- used as the Kafka key
    event_type     text        NOT NULL,        -- 'InspectionCompleted'
    payload        jsonb       NOT NULL,
    trace_id       text,                        -- propagate tracing across async
    created_at     timestamptz NOT NULL DEFAULT now()
);
```

```java
@Transactional
public void complete(...) {
    inspection.complete();
    estimateRepo.save(estimate);
    outboxRepo.append(InspectionCompleted.from(inspection, estimate));  // same tx
}   // ONE commit — state and event are now inseparable
```

Debezium tails the WAL and publishes. The event exists **iff** the transaction
committed. Delivery is at-least-once, which is why consumers dedupe (§3.5).

```json
// Debezium outbox connector
{
  "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
  "plugin.name": "pgoutput",
  "table.include.list": "carli.outbox",
  "transforms": "outbox",
  "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
  "transforms.outbox.route.by.field": "aggregate_type",
  "transforms.outbox.table.field.event.key": "aggregate_id",
  "transforms.outbox.table.field.event.payload": "payload"
}
```

> **The fallback worth knowing:** if Debezium is unavailable, a polling relay
> (`SELECT ... FOR UPDATE SKIP LOCKED LIMIT 100`, publish, delete) achieves the
> same guarantee with more latency and more database load. `SKIP LOCKED` is what
> makes it safe to run on every pod concurrently. Being able to describe both,
> and say why you'd prefer WAL-based, is the complete answer.

### 6.6 Topics, keys and ordering

| Topic | Partitions | Key | Retention |
|---|---|---|---|
| `carli.inspection.events.v1` | 12 | `org:stockNumber` | 7d |
| `carli.estimate.events.v1` | 12 | `org:stockNumber` | 7d |
| `carli.notification.commands.v1` | 6 | `recipientId` | 3d |
| `carli.masterdata.events.v1` | 1 | `cacheName` | 1d (compacted) |
| `carli.*.dlq.v1` | 3 | original | 30d |

**Key choice is the whole ordering story.** Kafka guarantees order *within a
partition only*. Keying by `org:stockNumber` puts every event for one vehicle in
one partition, so `InspectionStarted` → `InspectionCompleted` → `EstimateCreated`
arrive in order for that vehicle. Events for *different* vehicles have no
ordering relationship — which is correct, they're independent.

If we keyed randomly (round-robin), `EstimateCreated` could be processed before
`InspectionCompleted` and the consumer would see an estimate for an inspection
that (as far as it knows) isn't finished.

The trade-off to volunteer: **a hot key creates a hot partition.** If one
vehicle generated enormous traffic, one partition would bottleneck. Here that
can't happen — a vehicle is worked by one technician at a time — so vehicle-level
keying is safe. In a system where it *could*, you'd key at a coarser grain and
handle ordering in the consumer.

Partition count is a semi-permanent decision: **increasing partitions changes
key→partition mapping**, so previously-ordered keys can be split across
partitions and ordering breaks for in-flight data. Size for peak from the start.

### 6.7 Consumers

```java
@Component
public class InspectionEventConsumer {

    @KafkaListener(
        topics = "carli.inspection.events.v1",
        groupId = "notification-svc",
        concurrency = "3")                        // ≤ partitions/instances
    @Transactional
    public void handle(@Payload InspectionCompletedEvent e,
                       @Header(RECEIVED_KEY) String key,
                       Acknowledgment ack) {

        MDC.put("traceId", e.traceId());          // continuity across the async hop

        if (!processedEventRepo.tryMark("notification-svc", e.eventId())) {
            ack.acknowledge();                    // duplicate → drop (§3.5)
            return;
        }
        notificationService.notifyCompletion(e);
        ack.acknowledge();
    }
}
```

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false          # manual ack: commit AFTER processing
      auto-offset-reset: earliest        # never silently skip on a new group
      isolation-level: read_committed
      max-poll-records: 50
    listener:
      ack-mode: manual_immediate
```

`enable-auto-commit: false` is load-bearing. With auto-commit, the offset
advances on a timer regardless of whether processing succeeded — a crash mid-batch
silently loses messages. Manual ack after processing gives at-least-once.

**Rebalancing.** If processing exceeds `max.poll.interval.ms` (5 min default),
the broker assumes the consumer is dead and rebalances — the work is redone
elsewhere and duplicates appear. Either keep handlers fast or raise the interval
deliberately. This is a very common production surprise and a fair question.

### 6.8 Retry and DLQ

```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<String,Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template,
        (record, ex) -> new TopicPartition(record.topic() + ".dlq.v1", record.partition()));

    var backoff = new ExponentialBackOffWithMaxRetries(3);
    backoff.setInitialInterval(1_000);
    backoff.setMultiplier(2.0);
    backoff.setMaxInterval(10_000);

    var handler = new DefaultErrorHandler(recoverer, backoff);
    // Never retry what cannot succeed on retry:
    handler.addNotRetryableExceptions(
        DeserializationException.class,       // poison pill — the bytes won't change
        ValidationException.class);           // bad data — will fail identically
    return handler;
}
```

Classifying retryable vs non-retryable is the substance here. Retrying a
deserialization failure 3 times, then DLQing, wastes time and delays the
partition; retrying a transient SES throttle is exactly right. A poison pill on
a keyed partition **blocks every subsequent message for that key** until it is
DLQed — which is why non-retryable classification matters more than the retry
count.

DLQ operations: alarm on depth > 0, a replay tool that re-publishes to the source
topic after a fix, and 30-day retention so there is time to act.

### 6.9 Notifications — the email use case

Your example (`xx_email_sublet_ops`) and the event-driven case, both:

**Event-driven (inspection completed → notify the manager):**

```
complete-inspection (tx) ──► outbox ──► Debezium ──► Kafka
                                                       │
                                          notification-svc consumes
                                                       │
                                    ┌──────────────────┴───────────────┐
                                    │ 1. resolve recipients            │
                                    │    (role + org + shift)          │
                                    │ 2. check user notification prefs │
                                    │ 3. render template (Thymeleaf)   │
                                    │ 4. SES send                      │
                                    │ 5. record in notification_log    │
                                    └──────────────────────────────────┘
```

**Scheduled (the nightly sublet CSV):**

```java
@Scheduled(cron = "0 30 6 * * *", zone = "America/Phoenix")
@SchedulerLock(name = "subletDailyReport", lockAtMostFor = "PT30M")  // ShedLock
public void dailySubletReport() {
    for (Organization org : organizationRepo.findActive()) {
        // stream, don't materialise: no CLOB assembly, no 32k ceiling (D-6)
        try (Stream<SubletRow> rows = subletQuery.streamCompletedYesterday(org)) {
            String s3Key = csvWriter.writeToS3(rows, org);
            notificationPublisher.publish(new NotificationCommand(
                Template.SUBLET_DAILY, org.recipients(), s3Key));
        }
    }
}
```

`@SchedulerLock` is essential: with N pods, `@Scheduled` fires on **all of
them**, and without a distributed lock every manager gets N copies of the
report. ShedLock uses a database row as the lock. This is a classic
"we-moved-to-Kubernetes" bug.

Improvements over the PL/SQL version, concretely:
- Query and delivery are decoupled — an SES outage retries the send without
  re-running the query.
- The CSV is durable in S3 and auditable, not a transient `CLOB`.
- Failures go to a DLQ with alarms instead of a `WHEN OTHERS` handler (D-2).
- Timezone is explicit (`America/Phoenix`), fixing D-8's `-7/24` vs `-9/24`.
- Streaming, so a large day doesn't exhaust memory.

### 6.10 Exactly-once: the honest answer

Kafka offers transactions (`processing.guarantee=exactly_once_v2`) giving
exactly-once *within* Kafka (consume→process→produce atomically).

**We do not use it**, and the reasoning is the answer:

1. Our side effects are **external** — SES emails, LARS HTTP calls. Kafka
   transactions cannot cover those. Exactly-once inside Kafka plus an
   at-least-once email is still an at-least-once email.
2. It costs throughput (transaction coordination) and adds failure modes
   (hanging transactions blocking `read_committed` consumers).
3. **At-least-once delivery + idempotent consumers achieves the same observable
   outcome** at lower cost — and we need consumer idempotency regardless,
   because retries and rebalances exist.

> The general principle, worth stating plainly: *exactly-once delivery is
> impossible across system boundaries; exactly-once **processing** is achievable
> by making effects idempotent.* Candidates who claim to have implemented
> exactly-once delivery to an email provider are describing something that
> cannot exist.

---

**Next:** [07 — Frontend: React migration (abstract)](./07-frontend-react.md)
