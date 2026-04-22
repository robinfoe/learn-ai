# Spring Boot → Quarkus Dependency Map

Version: 1.0
Owner: ai-convert
Purpose: Track dependency replacements from Spring Boot source under `spring-src/` to Quarkus target under `quarkus-out/`

---

## 1. How to use this file

For each Spring dependency:
- mark the target Quarkus dependency or extension
- classify the mapping status
- note whether the migration path is:
  - **native**
  - **compatibility**
  - **manual review**
- capture any behavior risk

### Status values
- `mapped` = clear target dependency exists
- `compatibility` = use Quarkus Spring compatibility extension
- `manual-review` = no safe 1:1 dependency mapping
- `drop` = dependency not needed in target
- `defer` = keep for later decision

---

## 2. Core BOM and build structure

## 2.1 Parent and BOM mapping

| Spring source | Quarkus target | Status | Notes |
|---|---|---|---|
| `spring-boot-starter-parent` | Quarkus platform BOM | mapped | Quarkus uses BOM/import management rather than Spring Boot parent style |
| Spring Boot dependency management | Quarkus platform coordinates in dependencyManagement | mapped | Align all Quarkus extensions to same platform |
| Spring Boot Maven plugin | Quarkus Maven plugin | mapped | Build workflow changes |
| Spring Boot Gradle plugin | Quarkus Gradle plugin | mapped | Only if using Gradle |

### Rules
- Do not copy Spring Boot parent or starter assumptions directly
- Use a Quarkus platform-aligned dependency model
- Keep versions centralized through the Quarkus platform where possible

---

## 3. Web and REST

| Spring dependency | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-web` | `quarkus-rest` + JSON support as needed | mapped | native | Preferred REST stack |
| `spring-webmvc` | `quarkus-rest` | mapped | native | Rewrite annotations to Jakarta REST / Quarkus REST |
| `spring-boot-starter-webflux` | reactive Quarkus stack only if needed | manual-review | native | Not a blind replacement |
| Spring MVC annotations | `quarkus-spring-web` | compatibility | compatibility | Fast migration path |
| Jackson via Spring starter | Quarkus JSON extension | mapped | native | Confirm serializers/modules |

### Rules
- Prefer `quarkus-rest` for final-state code
- Use `quarkus-spring-web` only to reduce migration churn
- Review `ResponseEntity`, exception handling, and content negotiation carefully

---

## 4. Dependency injection and bean model

| Spring dependency / pattern | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-beans` usage | CDI / ArC | mapped | native | Prefer CDI bean model |
| Spring DI annotations | `quarkus-spring-di` | compatibility | compatibility | Good transitional path |
| `@Autowired`, `@ComponentScan`, related bean wiring assumptions | CDI / ArC rewrite | mapped | native | Some advanced wiring needs manual review |
| AOP-heavy Spring bean model | manual redesign | manual-review | manual-review | Check proxies, aspects, conditional wiring |

### Rules
- Prefer native CDI in final code
- Treat bean post-processors, custom scopes, and advanced wiring as manual review
- ArC is not equivalent to the full Spring container model

---

## 5. Validation

| Spring dependency | Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-validation` | `quarkus-hibernate-validator` | mapped | native | Straightforward |
| Jakarta validation annotations | same | mapped | native | Preserve DTO constraints |
| Spring method validation patterns | review with Quarkus validation behavior | manual-review | native | Confirm service-level validation behavior |

---

## 6. Data access and persistence

| Spring dependency | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-data-jpa` | `quarkus-hibernate-orm` + JDBC driver | mapped | native | Native JPA path |
| Spring Data JPA repositories | `quarkus-spring-data-jpa` | compatibility | compatibility | Fastest repository migration path |
| `spring-boot-starter-jdbc` | `quarkus-jdbc-*` + datasource config | mapped | native | Review SQL and tx behavior |
| `spring-jdbc` helper patterns | manual rewrite or plain JPA/JDBC | manual-review | native | Depends on usage style |
| Hibernate core through Spring | Quarkus Hibernate ORM | mapped | native | Re-check ORM config keys |
| Flyway via Spring Boot | Quarkus Flyway extension | mapped | native | Confirm migration lifecycle |
| Liquibase via Spring Boot | Quarkus Liquibase extension | mapped | native | Confirm startup behavior |

### Rules
- For quick migration, use Spring Data JPA compatibility
- For longer-term design, move to standard JPA or Panache only where it helps
- Do not switch to Panache automatically during migration

---

## 7. Transactions

| Spring dependency / feature | Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| Spring transaction management | Jakarta Transactions / Narayana JTA | mapped | native | Preserve boundaries carefully |
| `@Transactional` | `@Transactional` | mapped | native | Usually direct |
| advanced propagation / rollback behavior | explicit review | manual-review | native | Do not assume edge-case parity |
| `TransactionTemplate` | redesign / explicit transactional approach | manual-review | native | Usually manual rewrite |

---

## 8. Scheduling

| Spring dependency / feature | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| Spring scheduling | Quarkus scheduler | mapped | native | Preferred for final-state |
| `@Scheduled` with minimal change | `quarkus-spring-scheduled` | compatibility | compatibility | Good transitional path |
| Quartz in Spring | Quarkus Quartz if clustered or persistent scheduling needed | mapped | native | Review clustering and misfire semantics |

### Rules
- Review concurrency behavior explicitly
- Review timezone, cron syntax, retry, and cluster behavior
- Do not assume scheduling semantics are identical

---

## 9. Caching

| Spring dependency / feature | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-cache` | `quarkus-cache` | mapped | native | Default backend is Caffeine |
| Spring cache annotations retained | compatibility only if deliberately chosen | compatibility | compatibility | Review key generation behavior |
| distributed cache assumptions | Redis / Infinispan strategy review | manual-review | native | Review topology and invalidation semantics |

### Rules
- Validate cache key behavior
- Validate null caching and eviction behavior
- Validate whether local vs distributed cache is acceptable

---

## 10. Security

| Spring dependency | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-security` | Quarkus security extensions | manual-review | native | No blind 1:1 |
| `spring-security-oauth2-resource-server` | Quarkus OIDC / JWT | manual-review | native | Review authn/authz flows |
| `spring-security-oauth2-client` | Quarkus OIDC client-related approach | manual-review | native | Review login/token flows |
| Spring method security | Quarkus security annotations / policy rewrite | manual-review | native | Review role mapping |
| custom filters / entry points | Quarkus HTTP/security handlers | manual-review | native | Often manual rewrite |

### Rules
- Treat security migration as high-risk
- Do not declare parity without tests for authn, authz, token handling, and headers

---

## 11. HTTP clients and integration clients

| Spring dependency / pattern | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `RestTemplate` | Quarkus REST Client | manual-review | native | Manual rewrite |
| Spring WebClient | Quarkus reactive / REST client strategy | manual-review | native | Depends on interaction style |
| OpenFeign | Quarkus REST Client approach | manual-review | native | Review retry, headers, auth |
| Apache HttpClient via Spring wrappers | explicit Quarkus client strategy | manual-review | native | Confirm timeouts/interceptors |

---

## 12. Configuration and property binding

| Spring dependency / pattern | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `@ConfigurationProperties` support | `@ConfigMapping` | mapped | native | Preferred structured config |
| `@Value` property injection | `@ConfigProperty` | mapped | native | Good for simple values |
| Spring property binding compatibility | use only when necessary | compatibility | compatibility | Prefer explicit mapping |
| profile-specific property files | Quarkus profile config | mapped | native | Review naming and activation |

### Rules
- Prefer `@ConfigMapping` over scattered property lookups
- Build an explicit property map for every module
- Do not copy Spring property keys blindly

---

## 13. Testing

| Spring test dependency / pattern | Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-test` | `quarkus-junit5` + related test support | mapped | native | Tests need deliberate migration |
| `@SpringBootTest` | `@QuarkusTest` | mapped | native | Common top-level mapping |
| `@MockBean` | `@InjectMock` / Quarkus mocking | mapped | native | Review injection style |
| MockMvc | REST-assured / Quarkus test HTTP style | manual-review | native | Rewrite test idiom |
| Spring slice tests | Quarkus-focused test redesign | manual-review | native | No blind mapping |

### Rules
- Tests must prove behavior parity, not just compile
- Preserve JSON, status code, validation, and security assertions

---

## 14. Health, metrics, OpenAPI, and observability

| Spring dependency / feature | Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| `spring-boot-starter-actuator` | split into specific Quarkus extensions | mapped | native | No single identical starter |
| Actuator health | `quarkus-smallrye-health` | mapped | native | Path/payload may differ |
| metrics / micrometer setup | Quarkus metrics strategy | manual-review | native | Review existing consumers |
| Springdoc OpenAPI | `quarkus-smallrye-openapi` | mapped | native | Review generated spec differences |
| tracing / Sleuth-like setup | Quarkus OpenTelemetry strategy | manual-review | native | Review exporters and propagation |

---

## 15. Messaging and integration

| Spring dependency / feature | Preferred Quarkus target | Status | Migration mode | Notes |
|---|---|---|---|---|
| Spring Kafka | Quarkus Kafka / reactive messaging strategy | manual-review | native | Review programming model |
| Spring AMQP / Rabbit | Quarkus messaging approach | manual-review | native | Review topology/ack semantics |
| JMS starters | Quarkus JMS/provider-specific approach | manual-review | native | Check provider support |
| Spring Cloud Stream | manual redesign | manual-review | native | No blind mapping |

### Rules
- Review delivery guarantees, retry, DLQ, serialization, and tracing

---

## 16. Cloud and Spring ecosystem features

| Spring ecosystem feature | Quarkus target | Status | Notes |
|---|---|---|---|
| Spring Cloud Config | manual review / alternative config approach | manual-review | Re-architecture likely |
| Eureka / discovery | manual review | manual-review | Depends on runtime platform |
| Spring Gateway | manual review | manual-review | Usually different architecture |
| Resilience4j via Spring wrappers | Quarkus fault tolerance strategy | manual-review | Review annotations and semantics |
| Spring Batch | manual review | manual-review | Treat as separate migration track |

---

## 17. Common drop-or-rethink dependencies

| Spring / legacy dependency | Target action | Status | Notes |
|---|---|---|---|
| unnecessary starters pulling transitive libraries | remove and replace with explicit Quarkus extensions | drop | Quarkus favors explicitness |
| duplicate JSON libs pulled only through starters | rationalize | manual-review | Avoid conflicting serializers |
| devtools | use Quarkus dev mode instead | mapped | Different developer workflow |
| embedded servlet container assumptions | rethink around Quarkus HTTP model | manual-review | Review if servlet APIs are used |

---

## 18. Dependency worksheet template

Use this per migrated module:

| Source dependency | Source purpose | Target dependency / extension | Status | Migration mode | Risk | Notes |
|---|---|---|---|---|---|---|
| `spring-boot-starter-web` | REST endpoints | `quarkus-rest` | mapped | native | medium | check exception mapping |
| `spring-boot-starter-data-jpa` | persistence | `quarkus-hibernate-orm` | mapped | native | medium | check tx + lazy loading |
| Spring Data repository pattern | repository abstraction | `quarkus-spring-data-jpa` | compatibility | compatibility | low-medium | phase-1 migration |
| `spring-boot-starter-security` | auth/authz | Quarkus security stack | manual-review | native | high | no blind rewrite |

---

## 19. Final rules for this workspace

- Prefer native Quarkus dependencies in final-state code
- Use compatibility extensions only to reduce migration risk materially
- Record every non-trivial dependency decision
- Treat security, messaging, scheduling, caching, and HTTP client dependencies as explicit review areas
- Do not copy Spring starters into target assumptions