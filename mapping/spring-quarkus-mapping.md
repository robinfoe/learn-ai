# Spring → Quarkus Framework Mapping

This file documents the framework-level mapping decisions made during the
spring-petclinic → petclinic-quarkus migration.

See full migration notes: `quarkus-out/petclinic-quarkus/migration-notes.md`

## Quick reference

| Spring concept | Quarkus equivalent |
|---|---|
| `@SpringBootApplication` | none (Quarkus bootstraps automatically) |
| `@RestController` | `@Path` (JAX-RS) |
| `@GetMapping("/x")` | `@GET @Path("/x")` |
| `@PostMapping` | `@POST` |
| `@PutMapping` | `@PUT` |
| `@DeleteMapping` | `@DELETE` |
| `@PathVariable` | `@PathParam` |
| `@RequestParam` | `@QueryParam` |
| `@RequestBody` | implicit JAX-RS entity body |
| `@Autowired` | `@Inject` (CDI) |
| `@Service` + `@Component` | `@ApplicationScoped` |
| `@Repository` | `@ApplicationScoped` + `PanacheRepository<T>` |
| `JpaRepository<T,ID>` | `PanacheRepository<T>` |
| `@Transactional` (Spring) | `@Transactional` (Jakarta – different import!) |
| `@Cacheable("name")` | `@CacheResult(cacheName="name")` |
| `@CacheEvict("name")` | `@CacheInvalidateAll(cacheName="name")` |
| `ResponseEntity.ok(x)` | `Response.ok(x).build()` |
| `ResponseEntity.status(201).body(x)` | `Response.status(201).entity(x).build()` |
| `ResponseEntity.notFound().build()` | `Response.status(404).build()` |
| `ResponseEntity.noContent().build()` | `Response.noContent().build()` |
| `@Valid` + `BindingResult` | `@Valid` → `ConstraintViolationException` → HTTP 400 |
| `application.properties` + Spring profiles | `application.properties` with `%profile.key=value` |
| `spring.datasource.*` | `quarkus.datasource.*` |
| `spring.jpa.hibernate.ddl-auto` | `quarkus.hibernate-orm.database.generation` |
| `spring.sql.init.data-locations` | `quarkus.hibernate-orm.sql-load-script` |
| Spring Actuator `/health` | SmallRye Health `/q/health` |
| `@EnableCaching` | automatic with `quarkus-cache` extension |
| `OpenEntityManagerInView` filter | N/A – use `FetchType.EAGER` or `JOIN FETCH` |
| Thymeleaf templates | Qute templates (or separate SPA) |
| `spring-boot-devtools` | `quarkus:dev` (built-in live reload) |
