# PetClinic Quarkus — Conversion Summary

## Generated files

### pom.xml (updated)
Added:
- `quarkus-hibernate-orm-panache`  — PanacheRepositoryBase for all repositories
- `quarkus-jdbc-mysql` / `quarkus-jdbc-postgresql`  — production DB profiles
- `quarkus-smallrye-health`  — health endpoint at `/q/health`
- `quarkus-junit5` + `rest-assured`  — test support

Removed: `quarkus-junit` (legacy alias) replaced by `quarkus-junit5`

---

## File mapping

| Source | Target | Conversion type |
|--------|--------|----------------|
| `model/BaseEntity.java` | `model/BaseEntity.java` | native — unchanged Jakarta annotations |
| `model/NamedEntity.java` | `model/NamedEntity.java` | native — unchanged |
| `model/Person.java` | `model/Person.java` | native — unchanged |
| `vet/Specialty.java` | `vet/Specialty.java` | native — unchanged |
| `vet/Vet.java` | `vet/Vet.java` | native — dropped `@XmlRootElement`/`@XmlElement` (JAXB) |
| `vet/Vets.java` | `vet/Vets.java` | native — dropped JAXB, kept `getVetList()` for JSON shape |
| `vet/VetRepository.java` | `vet/VetRepository.java` | native — `Repository<Vet,Int>` → `PanacheRepositoryBase<Vet,Integer>` |
| `vet/VetController.java` | `vet/VetResource.java` | native — Spring MVC → JAX-RS `@Path` |
| `owner/PetType.java` | `owner/PetType.java` | native — unchanged |
| `owner/Visit.java` | `owner/Visit.java` | native — dropped `@DateTimeFormat` (Spring MVC only) |
| `owner/Pet.java` | `owner/Pet.java` | native — dropped `@DateTimeFormat`; added Jackson `READ_ONLY` on `getVisits()` |
| `owner/Owner.java` | `owner/Owner.java` | native — dropped `ToStringCreator`/`Assert` (Spring utils); added Jackson `READ_ONLY` on `getPets()` |
| `owner/PetTypeRepository.java` | `owner/PetTypeRepository.java` | native — `Repository` → `PanacheRepositoryBase` |
| `owner/OwnerRepository.java` | `owner/OwnerRepository.java` | native — `JpaRepository` + `Page` → `PanacheRepositoryBase` + `PanacheQuery` |
| `owner/OwnerController.java` | `owner/OwnerResource.java` | native — Spring MVC → JAX-RS |
| `owner/PetController.java` | `owner/PetResource.java` | native — `PetValidator` → inline validation in resource |
| `owner/VisitController.java` | `owner/VisitResource.java` | native |
| `system/WelcomeController.java` | `system/WelcomeResource.java` | native |
| `system/CrashController.java` | `system/CrashResource.java` | native |
| _(new)_ | `system/RuntimeExceptionMapper.java` | native — mirrors Spring Boot default error JSON shape |
| _(new)_ | `system/ConstraintViolationExceptionMapper.java` | native — maps `@Valid` failures to 400 |
| _(new)_ | `system/IllegalArgumentExceptionMapper.java` | native — maps not-found/bad-arg to 404/400 |

### Dropped — no Quarkus equivalent needed
- `PetClinicApplication.java` — replaced by Quarkus bootstrap
- `CacheConfiguration.java` — `quarkus-cache` needs no explicit config class
- `WebConfiguration.java` — i18n locale-switching via `?lang=` has no JAX-RS equivalent; see gap note below

---

## Key mapping decisions

### Cache
`@Cacheable("vets")` → `@CacheResult(cacheName="vets")` on `VetRepository.findAllVets()`.  
Cache is backed by Caffeine (in-memory) via `quarkus-cache`.  
JCache/Ehcache statistics (`setStatisticsEnabled(true)`) are **not preserved** — manual review needed if cache metrics are required.

### Repositories
Spring Data `JpaRepository` → `PanacheRepositoryBase<T, Integer>`.  
`Page<Owner>` + `Pageable` → `PanacheQuery<Owner>` with `.page(Page.of(index, size))`.  
`owners.findById(id)` → `findByIdOptional(id)`.

### PetValidator (Spring `org.springframework.validation.Validator`)
No JAX-RS/CDI equivalent.  
Validation logic inlined in `PetResource`:
- name not blank
- type required on new pet
- birthDate required
- no duplicate name within the same owner

### Validation error response
Spring: `BindingResult` → returns form view with errors.  
Quarkus: `@Valid` throws `ConstraintViolationException` → `ConstraintViolationExceptionMapper` → HTTP 400 `{"errors": {...}}`.

### Redirect after POST
Spring: `RedirectAttributes` → 302 redirect.  
Quarkus: `Response.status(303).location(URI.create(...))` → 303 See Other.

### `@InitBinder` / `@ModelAttribute`
Spring MVC only. Dropped. ID disallow-list handled explicitly in resource layer.

### @Transactional
Import changed from `org.springframework.transaction.annotation.Transactional` to `jakarta.transaction.Transactional`. Applied to write methods in resource classes.

### Jackson collection access
`Owner.getPets()` and `Pet.getVisits()` annotated with `@JsonProperty(access = READ_ONLY)` to:
- serialize them in GET responses
- prevent Jackson from populating them from request bodies (which would trigger cascade persists)

### `ToStringCreator` / `Assert`
Spring utilities with no Jakarta equivalent.  
Replaced with `String.format`/plain concat and `Objects.requireNonNull`.

---

## Known risks

| Area | Risk | Severity |
|------|------|----------|
| Cache | Caffeine replaces JCache/Ehcache; eviction config is different | Medium |
| `@Transactional` propagation | Nested transaction semantics may differ; especially in Owner.addVisit | Medium |
| Pagination ordering | Panache `Sort.ascending("lastName")` matches Spring's `Pageable(Sort.by("lastName"))` intent but needs runtime verification | Low |
| `@OrderBy("date ASC")` on visits | JPQL property name `date` → `visit_date` column; Hibernate should resolve correctly | Low |
| Jackson LocalDate | `quarkus-rest-jackson` includes JSR310 module; `LocalDate` serializes as `[yyyy,MM,dd]` array by default unless Jackson date module is configured | Medium |
| i18n (`WebConfiguration`) | Locale-switching (`?lang=`) not migrated | Low (REST API) |
| Vets endpoint `.html` path | `@Path(".html")` may need escaping in some JAX-RS implementations | Medium |

---

## LocalDate JSON format — action required

By default, Jackson serializes `LocalDate` as an array `[2020,1,1]` unless `SerializationFeature.WRITE_DATES_AS_TIMESTAMPS` is disabled.

Add to `application.properties`:
```properties
quarkus.jackson.write-dates-as-timestamps=false
```

This produces ISO-8601 string format `"2020-01-01"` which is the expected format for API clients.

---

## Recommended runtime checks

1. `GET /vets` — verify `$.vetList[0].id` present
2. `GET /vets` twice — verify second call is served from cache (no DB log)
3. `POST /owners/new` with valid body — verify 303 + Location
4. `POST /owners/new` with `telephone` = non-digits — verify 400
5. `POST /owners/{id}/pets/new` with duplicate name — verify 400
6. `POST /owners/{id}/pets/{petId}/visits/new` with blank description — verify 400
7. `GET /oups` — verify 500 + `message` field = expected string
8. MySQL profile — verify schema migration and seed data match H2 behavior
