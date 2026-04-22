# Spring Boot → Quarkus Mapping Reference

Version: 1.0
Owner: ai-convert
Scope: Migration reference for converting Spring Boot applications under `spring-src/` into Quarkus applications under `quarkus-out/`

---

## 1. How to use this file

This file defines the preferred migration rules for this workspace.

For each source construct, classify the migration into one of 3 paths:

1. **Preferred native Quarkus mapping**
   - Use Quarkus / Jakarta / MicroProfile idioms directly
   - Best long-term target

2. **Compatibility mapping**
   - Use Quarkus Spring compatibility extensions temporarily
   - Good for faster migration or phased conversion

3. **Manual review required**
   - No safe 1:1 mapping
   - Must be reviewed before generating final target code

---

## 2. Migration strategy modes

### Mode A — Fast compatibility migration
Use Quarkus Spring compatibility where possible:
- Spring DI compatibility
- Spring Web compatibility
- Spring Data JPA compatibility
- Spring Scheduled compatibility

Best when:
- large codebase
- low tolerance for code churn
- you want to land quickly first, then modernize later

### Mode B — Native Quarkus migration
Convert to:
- Jakarta REST / Quarkus REST
- CDI / ArC
- SmallRye Config / `@ConfigMapping`
- Quarkus testing model
- Quarkus scheduler / cache / security APIs

Best when:
- you want cleaner long-term architecture
- you can spend more effort during migration
- native-image friendliness and framework alignment matter

### Recommended rule for this workspace
- Prefer **native Quarkus mapping** for new generated target code
- Use **compatibility mapping** only when:
  - it materially reduces risk
  - the source feature is heavily Spring-specific
  - a direct native conversion would create excessive churn

---

## 3. High-level technology mapping

| Spring Boot area | Preferred Quarkus target | Compatibility option | Notes |
|---|---|---|---|
| Dependency Injection | CDI / ArC | Spring DI extension | Prefer CDI in final target |
| REST API | Quarkus REST / Jakarta REST | Spring Web extension | Prefer Quarkus REST in final target |
| Validation | Hibernate Validator / Jakarta Validation | same | Usually straightforward |
| Transactions | Jakarta Transactions / Narayana JTA | same | Preserve transaction boundaries carefully |
| Config binding | `@ConfigMapping`, `@ConfigProperty` | Spring Boot properties compatibility where needed | Prefer explicit config mapping |
| Data access | Hibernate ORM / Panache or JPA | Spring Data JPA extension | Panache is optional, not required |
| Scheduling | Quarkus Scheduler / Quartz if clustered | Spring Scheduled extension | Review concurrency semantics |
| Caching | Quarkus Cache | Spring Cache compatibility if retained | Default backend is Caffeine |
| OpenAPI | SmallRye OpenAPI | N/A | Replace Springdoc as needed |
| Testing | `@QuarkusTest`, component tests, `@InjectMock` | N/A | Rework tests deliberately |
| Health | SmallRye Health | N/A | Replace Actuator health endpoints |
| Metrics | Quarkus metrics extension(s) | N/A | Review existing observability needs |
| External REST client | Quarkus REST Client | N/A | Replace `RestTemplate` / Feign patterns manually |
| Security | Quarkus Security / OIDC / JWT | Spring Security compatibility in some cases | Must review per use case |

---

## 4. Dependency mapping

## 4.1 Core platform

| Spring Boot dependency | Preferred Quarkus dependency / extension | Notes |
|---|---|---|
| `spring-boot-starter` | Quarkus BOM + core extensions | Quarkus is extension-driven rather than starter-driven |
| `spring-boot-starter-web` | `quarkus-rest`, JSON extension as needed | Prefer Quarkus REST |
| `spring-boot-starter-validation` | `quarkus-hibernate-validator` | Direct mapping |
| `spring-boot-starter-data-jpa` | `quarkus-hibernate-orm`, JDBC driver | Or use Spring Data JPA compatibility |
| `spring-boot-starter-jdbc` | `quarkus-jdbc-*`, datasource config | Review transaction semantics |
| `spring-boot-starter-test` | `quarkus-junit5`, Mockito support as needed | Tests usually need explicit migration |
| `spring-boot-starter-actuator` | `quarkus-smallrye-health`, metrics / telemetry extensions | Split features explicitly |
| `spring-boot-starter-cache` | `quarkus-cache` | Review backend and key semantics |
| `spring-boot-starter-security` | Quarkus security extensions | Manual review usually required |
| `spring-boot-starter-oauth2-resource-server` | Quarkus OIDC / JWT extensions | Manual review required |
| `spring-boot-starter-oauth2-client` | Quarkus OIDC client-related extensions | Manual review required |
| `spring-boot-starter-webflux` | Quarkus reactive stack only if truly needed | Not a blind 1:1 replacement |

## 4.2 Compatibility dependencies

| Spring feature retained | Quarkus compatibility extension |
|---|---|
| Spring DI annotations | `quarkus-spring-di` |
| Spring Web annotations | `quarkus-spring-web` |
| Spring Data JPA repositories | `quarkus-spring-data-jpa` |
| Spring Scheduled | `quarkus-spring-scheduled` |

## 4.3 Observability and docs

| Spring ecosystem | Quarkus target |
|---|---|
| Springdoc OpenAPI | `quarkus-smallrye-openapi` |
| Actuator health | `quarkus-smallrye-health` |
| Micrometer / metrics setup | review current Quarkus metrics strategy |
| Sleuth / tracing | review Quarkus OpenTelemetry strategy |

---

## 5. Annotation mapping

## 5.1 Dependency injection and bean lifecycle

| Spring | Preferred Quarkus | Compatibility | Notes |
|---|---|---|---|
| `@Component` | `@ApplicationScoped` or other CDI scope | keep via Spring DI extension only if needed | Choose scope deliberately |
| `@Service` | `@ApplicationScoped` | Spring DI extension | Usually `@ApplicationScoped` |
| `@Repository` | `@ApplicationScoped` | Spring DI extension | Persistence exception translation needs review |
| `@Controller` | `@Path` endpoint or MVC equivalent pattern | Spring Web extension | Usually become REST resources in API services |
| `@RestController` | `@Path` + response annotations / JSON | Spring Web extension | Prefer Jakarta REST |
| `@Autowired` | `@Inject` | Spring DI extension | Prefer constructor injection |
| `@Qualifier` | `@Named` / CDI qualifier | Spring DI extension | Custom qualifier rewrite may be needed |
| `@Primary` | CDI alternatives / explicit qualifiers | Spring DI extension | Manual review often needed |
| `@PostConstruct` | `@PostConstruct` | same | Usually direct |
| `@PreDestroy` | `@PreDestroy` | same | Usually direct |
| `@Lazy` | manual review | maybe compatibility only | Review lifecycle assumptions |
| `@Value` | `@ConfigProperty` | Spring properties compatibility where needed | Prefer structured config |

### Scope mapping guidance

| Spring scope | Quarkus / CDI target | Notes |
|---|---|---|
| singleton | `@ApplicationScoped` | Most common mapping |
| prototype | `@Dependent` | Review lifecycle expectations |
| request | `@RequestScoped` | Common web-scoped mapping |
| session | manual review | Depends on app model and HTTP session design |

---

## 5.2 REST endpoint annotations

| Spring MVC | Preferred Quarkus REST | Compatibility | Notes |
|---|---|---|---|
| `@RestController` | `@Path` + REST resource class | Spring Web extension | Prefer native Quarkus REST |
| `@RequestMapping` | `@Path` | Spring Web extension | Method/path decomposition required |
| `@GetMapping` | `@GET` + `@Path` | Spring Web extension | Direct concept mapping |
| `@PostMapping` | `@POST` + `@Path` | Spring Web extension | Direct concept mapping |
| `@PutMapping` | `@PUT` + `@Path` | Spring Web extension | Direct concept mapping |
| `@DeleteMapping` | `@DELETE` + `@Path` | Spring Web extension | Direct concept mapping |
| `@PatchMapping` | `@PATCH` + `@Path` | Spring Web extension | Confirm media type semantics |
| `@RequestBody` | body parameter | Spring Web extension | Preserve JSON contract |
| `@PathVariable` | `@PathParam` | Spring Web extension | Preserve names exactly |
| `@RequestParam` | `@QueryParam` | Spring Web extension | Preserve required/default rules |
| `@RequestHeader` | `@HeaderParam` | Spring Web extension | Preserve case/required rules |
| `@ResponseStatus` | explicit `Response` or framework behavior | Spring Web extension | Review default codes |
| `ResponseEntity<T>` | `Response` or direct return type | N/A | Choose case-by-case |
| `@ControllerAdvice` | `ExceptionMapper` / global exception handling | N/A | Manual rewrite usually needed |
| `@ExceptionHandler` | `ExceptionMapper` | N/A | Preserve status/body carefully |
| `@CrossOrigin` | Quarkus CORS config / filter strategy | N/A | Review globally vs per-endpoint |

### REST conversion rules
- Preserve:
  - route path
  - HTTP method
  - media types
  - request and response DTOs
  - status code behavior
  - validation behavior
  - exception body structure
- Do not silently change:
  - `ResponseEntity` semantics
  - null/empty response handling
  - pagination defaults
  - error envelope structure

---

## 5.3 Validation annotations

| Spring / Jakarta Validation usage | Quarkus target | Notes |
|---|---|---|
| `@Valid` | `@Valid` | Direct |
| `@Validated` | usually keep validation intent, may need method validation review | Review service-layer method validation |
| `@NotNull`, `@NotBlank`, `@Size`, etc. | same Jakarta validation annotations | Direct |
| Binding / validation error handling | Quarkus validation + exception mapping | Review error payload parity |

### Validation rules
- Preserve DTO field constraints exactly
- Preserve method parameter validation where used
- Confirm HTTP 400 / error response behavior
- Review custom validators and groups manually

---

## 5.4 Transactions

| Spring | Quarkus | Notes |
|---|---|---|
| `@Transactional` | `@Transactional` (Jakarta Transactions) | Common mapping |
| propagation rules | manual review against Jakarta transaction semantics | Do not assume identical edge-case behavior |
| rollback rules | manual review | Explicit rollback policies should be checked |
| `TransactionTemplate` | manual rewrite | Usually refactor to declarative or explicit JTA approach |

### Transaction rules
- Preserve transaction boundaries around:
  - create/update/delete flows
  - outbox/event publication patterns
  - multi-repository write flows
- Review:
  - nested transaction assumptions
  - async boundaries
  - checked-exception rollback behavior
  - lazy loading behavior outside transaction

---

## 5.5 Scheduling

| Spring | Preferred Quarkus | Compatibility | Notes |
|---|---|---|---|
| `@Scheduled` | `@Scheduled` from Quarkus scheduler | Spring Scheduled extension | Native preferred |
| cron expressions | Quarkus scheduler / Quartz if clustered | Spring Scheduled extension | Confirm expression semantics |
| clustered scheduling | Quartz extension | N/A | Needed for clustered coordination |
| concurrent execution assumptions | manual review | N/A | Quarkus scheduler allows concurrent execution by default |

### Scheduling rules
- Verify:
  - cron or interval equivalence
  - timezone handling
  - misfire / retry assumptions
  - concurrency behavior
  - clustered vs single-node intent

---

## 5.6 Caching

| Spring Cache | Preferred Quarkus Cache | Compatibility | Notes |
|---|---|---|---|
| `@Cacheable` | `@CacheResult` | Spring cache compatibility if retained | Review key semantics |
| `@CacheEvict` | `@CacheInvalidate` / `@CacheInvalidateAll` | compatibility if retained | Review invalidation breadth |
| `@CachePut` | manual review / redesign | compatibility may help | Check write-through intent |
| cache manager config | Quarkus cache config | compatibility may help | Default backend is Caffeine |

### Cache rules
- Review:
  - key generation differences
  - null caching behavior
  - TTL / eviction behavior
  - backend choice
  - distributed cache requirements

---

## 5.7 Configuration

### Property injection and binding

| Spring | Preferred Quarkus | Compatibility | Notes |
|---|---|---|---|
| `@Value("${x.y}")` | `@ConfigProperty(name = "x.y")` | Spring Boot properties compatibility if retained | Prefer typed config |
| `@ConfigurationProperties` | `@ConfigMapping(prefix = "...")` | compatibility layer only if needed | Preferred structured mapping |
| `Environment` access | config injection / mapping | N/A | Avoid scattered string lookups |
| `application.yml` / `application.properties` | Quarkus config | N/A | Explicit key mapping required |
| Spring profiles | Quarkus profiles | N/A | Review activation model and names |

### Config migration rules
- Create a property mapping table for every migrated module
- Mark each property as:
  - direct mapping
  - renamed mapping
  - manual review
  - deprecated / removed
- Preserve:
  - defaults
  - environment overrides
  - profile-specific values
  - secrets handling
  - feature toggles

### Suggested property mapping status template

| Source key | Target key | Status | Notes |
|---|---|---|---|
| `server.port` | `quarkus.http.port` | renamed | verify env overrides |
| `spring.application.name` | app naming strategy | manual review | depends on usage |
| `spring.datasource.*` | `quarkus.datasource.*` | renamed | verify driver and tx settings |
| `spring.jpa.*` | `quarkus.hibernate-orm.*` | renamed | verify semantics individually |
| `management.*` | health/metrics/openapi equivalents | manual review | no blind 1:1 mapping |

---

## 5.8 Data access

## Option 1 — Compatibility path
Keep repository model close to Spring:
- use Spring Data JPA compatibility extension
- keep repository interfaces where possible
- fastest migration path

## Option 2 — Native path
Convert to:
- standard JPA with CDI-managed repositories
- optionally Panache for simpler patterns

### Repository mapping

| Spring Data | Preferred Quarkus target | Compatibility | Notes |
|---|---|---|---|
| `JpaRepository<T, ID>` | JPA repository bean or Panache repository | Spring Data JPA extension | Compatibility is fastest |
| `CrudRepository<T, ID>` | repository bean / Panache | Spring Data JPA extension | Fine either way |
| derived query methods | manual review or retain via compatibility | Spring Data JPA extension | Good candidate for compatibility first |
| `@Query` JPQL/native | manual port/review | Spring Data JPA extension | Confirm query semantics |
| paging and sorting | manual review | compatibility may reduce churn | Verify API contract |
| projections | manual review | compatibility may help | Check serialization/use cases |

### JPA entity mapping

| Spring / JPA usage | Quarkus target | Notes |
|---|---|---|
| `@Entity` | same | Direct |
| `@Table` | same | Direct |
| `@Id`, `@GeneratedValue` | same | Direct |
| `@ManyToOne`, `@OneToMany`, etc. | same | Direct but review fetch/lazy use |
| auditing annotations | manual review | Spring Data auditing may need rewrite |
| entity listeners | usually portable but review wiring | Check lifecycle assumptions |

### Data access review checklist
- lazy loading expectations
- transaction boundaries
- exception translation expectations
- pagination and sorting response format
- native query portability
- auditing behavior
- boot-time schema generation expectations

---

## 5.9 External HTTP clients

| Spring | Preferred Quarkus | Notes |
|---|---|---|
| `RestTemplate` | Quarkus REST Client | Manual rewrite |
| `WebClient` | Quarkus reactive / REST client strategy | Depends on app model |
| OpenFeign | review Quarkus REST Client / alternative patterns | Usually manual |

### Client migration rules
- preserve:
  - base URL config
  - timeouts
  - interceptors / headers
  - auth propagation
  - retry/circuit breaker behavior
  - serialization behavior

---

## 5.10 Security

| Spring Security usage | Quarkus target | Notes |
|---|---|---|
| method security annotations | Quarkus security annotations / policy mapping | Manual review |
| OAuth2 resource server | Quarkus OIDC / JWT | Manual review |
| OAuth2 client | Quarkus OIDC client approach | Manual review |
| custom filters | Quarkus filters / handlers / security pipeline | Manual rewrite often needed |
| form login / sessions | manual review | Depends on app type |
| CORS/security headers | Quarkus HTTP/security config | Review centrally |

### Security migration rule
Security must be migrated module-by-module and reviewed explicitly.
Do not claim direct parity without checking:
- authn flow
- authz rules
- role mapping
- token propagation
- session behavior
- CSRF/CORS/header behavior

---

## 5.11 Testing

| Spring test style | Quarkus target | Notes |
|---|---|---|
| `@SpringBootTest` | `@QuarkusTest` | Common top-level mapping |
| sliced Spring tests | Quarkus component / focused tests | Manual redesign sometimes needed |
| `@MockBean` | `@InjectMock` or Quarkus mock strategy | Review scope and injection model |
| MockMvc | REST-assured / Quarkus test HTTP style | Manual rewrite |
| test property overrides | Quarkus test config override options | Review approach per test type |

### Testing migration rules
- rewrite tests to prove parity, not just compile
- preserve:
  - status code assertions
  - JSON shape assertions
  - validation assertions
  - security assertions
  - transaction / persistence assertions
- add explicit regression tests for:
  - exception mapping
  - serialization formats
  - profile-specific config
  - scheduled job behavior
  - cache behavior where important

---

## 5.12 OpenAPI / API docs

| Spring ecosystem | Quarkus target | Notes |
|---|---|---|
| Springdoc / Swagger setup | SmallRye OpenAPI + Swagger UI | Review path/customization |
| annotation-driven OpenAPI | MicroProfile OpenAPI annotations as needed | Review generated spec differences |

---

## 5.13 Health / management endpoints

| Spring Actuator | Quarkus target | Notes |
|---|---|---|
| `/actuator/health` | SmallRye Health endpoints | Path and payload may differ |
| readiness / liveness | SmallRye Health readiness/liveness | Common mapping |
| info / custom management endpoints | manual review | Rebuild only needed endpoints |
| metrics | Quarkus metrics strategy | Review consumer expectations |

---

## 6. Source-to-target folder mapping rules

| Source location | Target location |
|---|---|
| `spring-src/<repo>/src/main/java/.../controller/*` | `quarkus-out/<repo>/src/main/java/.../api/*` or matching package |
| `spring-src/<repo>/src/main/java/.../service/*` | `quarkus-out/<repo>/src/main/java/.../service/*` |
| `spring-src/<repo>/src/main/java/.../repository/*` | `quarkus-out/<repo>/src/main/java/.../repository/*` |
| `spring-src/<repo>/src/main/java/.../config/*` | `quarkus-out/<repo>/src/main/java/.../config/*` |
| `spring-src/<repo>/src/main/resources/application.*` | `quarkus-out/<repo>/src/main/resources/application.properties` or chosen target config |
| `spring-src/<repo>/src/test/java/...` | `quarkus-out/<repo>/src/test/java/...` |

### Package naming rule
- Keep package names stable unless there is a strong reason to change them
- If controllers become resources, package rename such as `controller` → `api` is acceptable
- Record any non-trivial package rename in `mapping/package-map.md`

---

## 7. Risk classes

### Low-risk mappings
Usually straightforward:
- JPA entity annotations
- validation annotations
- simple CDI injection
- simple REST endpoints
- basic config injection

### Medium-risk mappings
Need review:
- `ResponseEntity`
- exception handling
- repository derived queries
- pagination/sorting
- scheduled jobs
- caching
- OpenAPI generation changes

### High-risk mappings
Manual review required:
- Spring Security
- Spring Cloud patterns
- Feign / `RestTemplate` rewrites
- transaction propagation edge cases
- custom bean lifecycle tricks
- conditional beans
- reflection-heavy frameworks
- AOP-heavy behavior
- actuator custom endpoints
- eventing / async workflows
- session-heavy MVC apps

---

## 8. Manual review required list

Always flag these for explicit human review:

- `@ControllerAdvice`
- `@ExceptionHandler`
- `ResponseEntity` with complex status/header logic
- `@Primary`
- custom `BeanPostProcessor`
- Spring AOP aspects
- conditional bean creation (`@Conditional*`)
- Spring Security config
- method-level security
- custom servlet filters / interceptors
- `RestTemplate`, Feign, WebClient integrations
- Spring Cloud Config, discovery, circuit breaker, gateway features
- Actuator custom endpoints
- Spring Batch
- WebFlux / Reactor-specific flows
- distributed scheduling assumptions
- distributed caching assumptions
- Spring Session
- Spring Events with complex transactional sequencing

---

## 9. Generation contract for agents

When converting any file, the generator must return:

1. **Source file path**
2. **Target file path**
3. **Mapping type**
   - native
   - compatibility
   - manual-review-assisted
4. **Key mapping summary**
5. **Known risks**
6. **Recommended tests**

---

## 10. Example conversion patterns

## 10.1 Controller

### Source
- `@RestController`
- `@RequestMapping("/customers")`
- `@GetMapping("/{id}")`

### Preferred target
- `@Path("/customers")`
- `@GET`
- `@Path("/{id}")`

### Checks
- path unchanged
- status code unchanged
- JSON unchanged
- validation unchanged
- exception handling unchanged

## 10.2 Service

### Source
- `@Service`
- constructor injection
- `@Transactional`

### Preferred target
- `@ApplicationScoped`
- constructor injection or CDI injection
- `@Transactional`

### Checks
- method signatures unchanged
- side effects unchanged
- rollback semantics reviewed

## 10.3 Config

### Source
- `@ConfigurationProperties(prefix = "customer")`

### Preferred target
- `@ConfigMapping(prefix = "customer")`

### Checks
- defaults preserved
- profile overrides preserved
- env overrides preserved

---

## 11. Property mapping worksheet template

Use this table per module:

| Source property | Target property | Type | Status | Default preserved | Profile reviewed | Notes |
|---|---|---|---|---|---|---|
| `server.port` | `quarkus.http.port` | direct rename | mapped | yes | yes | |
| `spring.datasource.url` | `quarkus.datasource.jdbc.url` | rename | mapped | yes | yes | verify driver |
| `spring.jpa.hibernate.ddl-auto` | review target ORM config | semantic | manual review | TBD | TBD | confirm behavior |
| `management.endpoints.web.exposure.include` | health/metrics/openapi strategy | conceptual | manual review | TBD | TBD | not direct |

---

## 12. Decision log template

For any non-trivial mapping, record:

- Source construct:
- Source file:
- Target construct:
- Mapping type:
- Why chosen:
- Known risk:
- Tests added:
- Deferred cleanup:

---

## 13. Final rules for this workspace

- `spring-src/` is read-only
- `quarkus-out/` is the only target for generated code
- Prefer native Quarkus mappings for final-state code
- Use compatibility extensions only when they reduce migration risk materially
- Mark high-risk areas explicitly
- Never assume parity for security, transactions, scheduling, caching, or exception handling without tests