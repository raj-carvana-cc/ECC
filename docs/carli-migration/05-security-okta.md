# 05 — Security: Okta, OAuth2/OIDC, Authorization

---

## 5.1 The defect being fixed

Today, identity is an HTTP header:

```
POST /ords/xxvpsdev/vps/inspection/complete-inspection?org=PHX-IC&stockNo=2001873748
userName: raj.jagdale@carvana.com
```

That string is written directly into `CREATED_BY` / `LAST_UPDATED_BY` and is
used for attribution on financial approvals. Anyone who can reach the endpoint
can set it to any value. There is no authentication binding whatsoever — the
audit trail is decorative.

**Target:** identity derives from a cryptographically signed JWT issued by Okta.
The `userName` header is not merely ignored — its presence on a request is
logged as a security event during the transition, because after cutover the only
thing that sends it is something replaying old traffic.

---

## 5.2 Flow: Authorization Code + PKCE, with a BFF

Per ADR-006, the SPA never holds a refresh token in JavaScript.

```
Browser (React)          BFF (Spring)           Okta                  API
     │                        │                   │                    │
 1.  │ GET /app               │                   │                    │
     │ 302 → /oauth2/authorize with               │                    │
     │   code_challenge=S256(verifier)            │                    │
     │────────────────────────────────────────────►                    │
 2.  │            user authenticates (+MFA)       │                    │
     │◄───────────────────────────────────────────│                    │
     │ 302 → /callback?code=...&state=...         │                    │
 3.  │───────────────────────►│                   │                    │
     │                        │ POST /oauth2/token│                    │
     │                        │  code + verifier  │                    │
     │                        │  + client_secret  │                    │
     │                        │──────────────────►│                    │
     │                        │◄──────────────────│                    │
     │                        │ access + refresh + id token            │
 4.  │◄───────────────────────│                   │                    │
     │  Set-Cookie: SESSION=..; HttpOnly; Secure; SameSite=Strict      │
     │  (refresh token stays server-side, never reaches JS)            │
 5.  │  fetch('/api/v1/...', {credentials:'include'})                  │
     │───────────────────────►│                   │                    │
     │                        │ attach Bearer <access_token>           │
     │                        │───────────────────────────────────────►│
     │                        │                   │  validate JWT      │
     │◄───────────────────────│◄──────────────────────────────────────│
```

**Why PKCE even though the BFF is confidential?** PKCE binds the authorization
code to the client instance that started the flow. It costs nothing and defends
against code interception/injection independently of client authentication.
OAuth 2.1 makes it mandatory for all clients; there is no reason to omit it.

**Why not the implicit flow?** Deprecated. Tokens land in the URL fragment,
leaking into browser history, `Referer` headers and server logs, with no refresh
token and no client authentication.

**Why not store the access token in `localStorage`?** Any XSS — including one in
a transitive npm dependency — reads it and exfiltrates it. For an application
where `Approver` / `CentralApprover` roles authorise vehicle repair spend, token
theft is direct financial loss. The BFF costs one hop and removes the entire
class of attack.

**What the BFF costs, stated honestly:** a stateful component (session store in
Redis), an extra network hop (~2–5ms), and session-affinity or shared-session
handling across pods. Accepted for the threat model. For a read-only internal
dashboard I would use in-memory tokens with silent refresh instead and say so.

---

## 5.3 Resource server configuration

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity                       // enables @PreAuthorize
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
          .securityMatcher("/api/**")
          .authorizeHttpRequests(a -> a
              .requestMatchers("/api/v1/health", "/api/v1/info").permitAll()
              .requestMatchers(HttpMethod.GET, "/api/v1/master-data/**")
                  .hasAnyRole("ASSOCIATE","MANAGER","APPROVER","SUPER_USER")
              .anyRequest().authenticated())
          .oauth2ResourceServer(o -> o
              .jwt(j -> j.jwtAuthenticationConverter(oktaConverter())))
          // stateless: no JSESSIONID on the API tier; the BFF holds session
          .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
          .csrf(csrf -> csrf.disable())      // safe ONLY because stateless+Bearer
          .headers(h -> h
              .contentSecurityPolicy(c -> c.policyDirectives(
                  "default-src 'self'; frame-ancestors 'none'; object-src 'none'"))
              .httpStrictTransportSecurity(hsts -> hsts
                  .includeSubDomains(true).maxAgeInSeconds(31536000)));
        return http.build();
    }

    @Bean
    JwtDecoder jwtDecoder(OktaProperties props) {
        NimbusJwtDecoder decoder = NimbusJwtDecoder
            .withJwkSetUri(props.jwkSetUri())        // JWKS cached, refreshed on kid miss
            .jwsAlgorithm(SignatureAlgorithm.RS256)  // pin: never accept 'none' or HS256
            .build();

        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
            new JwtTimestampValidator(Duration.ofSeconds(60)),   // exp/nbf + clock skew
            new JwtIssuerValidator(props.issuer()),              // iss
            new JwtClaimValidator<List<String>>("aud",
                aud -> aud != null && aud.contains(props.audience()))));
        return decoder;
    }
}
```

**The `csrf.disable()` line deserves a defence**, because it looks like a
finding: CSRF applies when the browser attaches credentials *ambiently* —
cookies. The API tier is stateless and authenticates only via an `Authorization`
header, which a cross-origin form post cannot set. **The BFF, however, does use
a session cookie and therefore keeps CSRF protection enabled** with the
double-submit pattern plus `SameSite=Strict`. Two tiers, two correct answers.

**Pinning the algorithm matters.** Accepting whatever `alg` the token declares
is how `alg: none` and RS256→HS256 confusion attacks work: the attacker signs
with the public key as an HMAC secret and the library validates it. Pin RS256.

### Token validation checklist

Every one of these; missing any is a vulnerability:

| Check | Failure if omitted |
|---|---|
| Signature (RS256, JWKS) | Forged tokens accepted |
| `alg` pinned | `none` / algorithm-confusion attack |
| `iss` matches your Okta org | Token from another tenant accepted |
| `aud` contains this API | Token minted for a different service is replayed here |
| `exp` / `nbf` (+60s skew) | Expired tokens accepted indefinitely |
| `kid` present in JWKS | Rotation breaks, or unknown key trusted |
| Scope/groups → authorities | Authenticated but unauthorised access |

---

## 5.4 Roles → authorities

The 7 VBCS roles (§1.2) become Okta groups, mapped to Spring authorities:

```java
@Component
public class OktaJwtAuthenticationConverter
        implements Converter<Jwt, AbstractAuthenticationToken> {

    private static final Map<String,String> GROUP_TO_ROLE = Map.of(
        "carli-associate",        "ROLE_ASSOCIATE",
        "carli-manager",          "ROLE_MANAGER",
        "carli-approver",         "ROLE_APPROVER",
        "carli-central-approver", "ROLE_CENTRAL_APPROVER",
        "carli-kick-approver",    "ROLE_KICK_APPROVER",
        "carli-super-user",       "ROLE_SUPER_USER",
        "carli-supplier",         "ROLE_SUPPLIER");

    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {
        List<String> groups = jwt.getClaimAsStringList("groups");
        Set<GrantedAuthority> authorities = groups == null ? Set.of()
            : groups.stream()
                    .map(GROUP_TO_ROLE::get)
                    .filter(Objects::nonNull)             // ignore unknown groups
                    .map(SimpleGrantedAuthority::new)
                    .collect(toSet());
        return new JwtAuthenticationToken(jwt, authorities, jwt.getSubject());
    }
}
```

Deliberately an **allow-list**: an unrecognised Okta group grants nothing. A
naive `"ROLE_" + group.toUpperCase()` would let anyone who can create an Okta
group name themselves into an authority.

### Multi-tenancy: organization scoping

Every endpoint takes `org`. Role alone is insufficient — a manager at PHX-IC
must not act on a vehicle at another site. Both checks always:

```java
@PreAuthorize("hasAnyRole('ASSOCIATE','MANAGER','SUPER_USER')")
@PostAuthorize("@orgAccess.canAccess(authentication, #org)")
public InspectionDetailsResponse getDetails(@RequestParam String org, ...) { ... }
```

```java
@Component("orgAccess")
public class OrgAccessEvaluator {
    public boolean canAccess(Authentication auth, String orgCode) {
        Jwt jwt = ((JwtAuthenticationToken) auth).getToken();
        if (auth.getAuthorities().contains(new SimpleGrantedAuthority("ROLE_SUPER_USER")))
            return true;
        List<String> allowed = jwt.getClaimAsStringList("carli_orgs");   // custom claim
        return allowed != null && allowed.contains(orgCode);
    }
}
```

The org list is an Okta custom claim populated from the user profile, so it is
signed and cannot be tampered with — as opposed to today, where `org` is simply
a query parameter with no authorization check at all.

### Approval limits (domain authorization)

Role checks answer *"may this user approve?"*. The domain answers *"may they
approve **this amount**?"* — that belongs in the domain layer, not an
annotation, because it is a business rule with its own tests:

```java
// recon-domain/estimate/ApprovalPolicy.java   — no Spring, unit-testable
public record ApprovalPolicy(Map<Role, Money> limits) {

    public void assertCanApprove(Role role, Money estimateTotal) {
        Money limit = limits.getOrDefault(role, Money.ZERO);
        if (estimateTotal.isGreaterThan(limit)) {
            throw new ApprovalLimitExceededException(role, estimateTotal, limit);
        }
    }
}
```

Limits are configuration (per organization), not code — they change without a
deploy. The distinction to be able to articulate: **authentication → filter;
coarse authorization → annotation; business authorization → domain object.**

---

## 5.5 Service-to-service

Batch jobs, the notification service and the integration service authenticate
with the **client-credentials** grant — no user is present:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          carli-notification:
            client-id: ${OKTA_SVC_CLIENT_ID}
            client-secret: ${OKTA_SVC_CLIENT_SECRET}     # from Secrets Manager
            authorization-grant-type: client_credentials
            scope: carli.notifications.send
        provider:
          okta:
            token-uri: https://carvana.okta.com/oauth2/default/v1/token
```

Scopes, not roles, for machine identities — a service principal has no
organizational membership. Grant the narrowest scope that works.

---

## 5.6 Secrets

D-3 found an API credential committed in source (line 193, commented out but
present in history). Rules:

1. **No secret in source, config file, or container image.** Enforced with
   `gitleaks` in pre-commit and CI.
2. **AWS Secrets Manager**, injected via the Secrets Store CSI driver as files,
   not environment variables — env vars leak into crash dumps, `/proc`, and
   child processes.
3. **Automatic rotation**: 30 days for database credentials (Aurora native
   rotation), 90 for partner API keys.
4. **IRSA** (IAM Roles for Service Accounts) so pods get AWS credentials from
   the EKS OIDC provider — no static AWS keys anywhere.
5. **The credential at line 193 is compromised and must be rotated**, regardless
   of the migration. Anything committed to git history is public within the
   organization forever.

---

## 5.7 Transition: shadow auth

Cutting over authentication and the API simultaneously would mean an outage
whose cause is ambiguous. So authentication migrates **first**, in shadow mode,
while ORDS is still serving:

| Stage | Behaviour | Duration |
|---|---|---|
| **1. Shadow** | Validate JWT if present; **still trust `userName`**. Log every mismatch between `jwt.sub` and the header, and every request with no token. | 2 weeks |
| **2. Enforce-warn** | Require a valid JWT. On mismatch, use `jwt.sub` and emit a warning metric. Header ignored for identity. | 2 weeks |
| **3. Enforce** | Reject requests without a valid JWT (401). Presence of `userName` raises a security event. | permanent |

Stage 1 answers the question you cannot answer from a design document: *which
clients, scripts, and integrations are actually calling this API?* In a system
with 64 ORDS modules and five years of history, there is always at least one
forgotten scheduled job. Finding it during shadow mode costs a log line; finding
it at cutover costs an incident.

---

## 5.8 Remaining controls

| Control | Implementation |
|---|---|
| Rate limiting | Bucket4j + Redis, keyed on `jwt.sub`; stricter buckets on write endpoints |
| Input validation | Bean Validation on DTOs; reject unknown JSON fields (`FAIL_ON_UNKNOWN_PROPERTIES`) |
| SQL injection | Parameterised everywhere (JPA/jOOQ/`JdbcClient`); `SET search_path` pinned on functions |
| Audit trail | `created_by`/`updated_by` from `jwt.sub` **only**; append-only `audit_event` table for state transitions |
| PII | Vehicle/stock data is not PII; user email is — redacted in logs via a Logback masking converter |
| Dependency scanning | OWASP Dependency-Check + Trivy on images, failing the build on High/Critical |
| TLS | Terminated at ALB; mTLS pod-to-pod inside the mesh; `sslmode=verify-full` to Aurora |

---

**Next:** [06 — Caching, Kafka & Async Processing](./06-caching-kafka-async.md)
