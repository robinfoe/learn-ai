# Spring Boot → Quarkus Package Map

Version: 1.0
Owner: ai-convert
Purpose: Track source-to-target package and file placement from `spring-src/` to `quarkus-out/`

---

## 1. How to use this file

This file records where source packages and files from the Spring Boot application should land in the Quarkus target project.

Use it to:
- keep generated output consistent
- avoid random package naming drift
- make source-to-target mapping reviewable
- support agent traceability during conversion

For each package or file:
- record source location
- record target location
- classify whether the move is:
  - **same package**
  - **renamed package**
  - **restructured**
- explain why if not a straight carry-over

---

## 2. Default package mapping policy

### General rule
Keep package names stable unless there is a strong reason to change them.

### Recommended conventions
- keep domain, service, repository, config, and dto packages close to source
- optionally rename `controller` → `api` or `resource` in the Quarkus target
- do not invent a new package taxonomy during migration unless there is a real need
- preserve module boundaries

### Allowed target naming choices
For REST-facing code, choose one convention and stay consistent:
- `...controller` → `...api`
- or `...controller` → `...resource`

### Workspace recommendation
Use:
- `controller` → `api`
- keep all other packages the same unless the source layout is clearly problematic

---

## 3. Top-level source-to-target project mapping

| Source project path | Target project path | Status | Notes |
|---|---|---|---|
| `spring-src/<source-repo>/` | `quarkus-out/<target-repo>/` | mapped | One source repo to one target repo |
| `spring-src/<source-repo>/src/main/java` | `quarkus-out/<target-repo>/src/main/java` | mapped | Main source path |
| `spring-src/<source-repo>/src/main/resources` | `quarkus-out/<target-repo>/src/main/resources` | mapped | Config and resource migration |
| `spring-src/<source-repo>/src/test/java` | `quarkus-out/<target-repo>/src/test/java` | mapped | Test migration |
| `spring-src/<source-repo>/src/test/resources` | `quarkus-out/<target-repo>/src/test/resources` | mapped | Review test config paths |

---

## 4. Standard package mapping rules

| Source package pattern | Target package pattern | Status | Notes |
|---|---|---|---|
| `..controller..` | `..api..` | renamed | Recommended for Quarkus REST resources |
| `..service..` | `..service..` | same-package | Preserve |
| `..repository..` | `..repository..` | same-package | Preserve unless repository model is redesigned |
| `..config..` | `..config..` | same-package | Preserve |
| `..dto..` | `..dto..` | same-package | Preserve external contracts |
| `..entity..` | `..entity..` | same-package | Preserve |
| `..model..` | `..model..` | same-package | Preserve unless overloaded/ambiguous |
| `..mapper..` | `..mapper..` | same-package | Preserve |
| `..exception..` | `..exception..` | same-package | Preserve |
| `..advice..` | `..exception..` or review | restructured | Controller advice usually becomes exception mappers |
| `..client..` | `..client..` | same-package | Preserve but review implementation |
| `..scheduler..` / `..job..` | same or `..scheduler..` | same-package | Keep intention explicit |
| `..security..` | `..security..` | same-package | Preserve package, but review contents carefully |

---

## 5. File-level mapping rules

## 5.1 Controllers / endpoints

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| `*Controller.java` | `*Resource.java` or `*Endpoint.java` | renamed | Choose one suffix and stay consistent |
| package `..controller` | package `..api` | renamed | Recommended |
| `@ControllerAdvice` classes | `*ExceptionMapper.java` | restructured | Manual rewrite usually needed |

### Recommended workspace convention
- package: `controller` → `api`
- class suffix: `Controller` → `Resource`

Example:
- `com.bank.customer.controller.CustomerController`
- becomes
- `com.bank.customer.api.CustomerResource`

---

## 5.2 Services

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| `*Service.java` | same filename by default | same-package | Preserve naming unless interface/impl split is being flattened |
| `*ServiceImpl.java` | same or simplified | review | Keep source traceability high |

### Service rule
Preserve service names unless there is a strong reason to simplify them.

---

## 5.3 Repositories

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| repository interfaces used with Spring Data | same filename if using compatibility | same-package | Fastest migration path |
| repository beans rewritten to native JPA | may remain same filename | review | Depends on implementation strategy |

### Repository rule
- If using `quarkus-spring-data-jpa`, keep names stable
- If moving to native repository beans, document any change clearly

---

## 5.4 Configuration classes

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| `*Config.java` | same or split by concern | review | Keep same where possible |
| `*Properties.java` | `*Config.java` / `*Configuration.java` / same class name | review | Depends on `@ConfigMapping` approach |

### Config rule
For `@ConfigurationProperties` migrations:
- keep config intent obvious
- target class name may stay the same if that helps traceability
- document prefix mapping explicitly

---

## 5.5 DTOs, entities, mappers

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| DTO classes | same | same-package | Preserve external contract |
| JPA entities | same | same-package | Preserve ORM mapping |
| MapStruct mappers / manual mappers | same | same-package | Preserve if behavior is unchanged |

---

## 5.6 Clients and integrations

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| `*Client.java` | same or `*RestClient.java` | review | Depends on Quarkus client approach |
| Feign-style interfaces | manual review | restructured | Often redesigned for Quarkus REST Client |

---

## 5.7 Scheduled jobs and background workers

| Source file pattern | Target file pattern | Status | Notes |
|---|---|---|---|
| `*Scheduler.java`, `*Job.java`, `*Task.java` | same by default | same-package | Preserve intent |
| Spring scheduling support files | review | review | Depends on native vs compatibility migration |

---

## 6. Resources mapping

| Source resource | Target resource | Status | Notes |
|---|---|---|---|
| `application.properties` | `application.properties` | same | Map keys explicitly |
| `application.yml` | `application.properties` or retained config strategy | review | Quarkus commonly uses properties |
| profile-specific config files | Quarkus profile-specific config | review | Preserve effective behavior |
| SQL migration files | same relative location where tool expects | same | Depends on Flyway/Liquibase choice |
| static resources | same if still needed | review | Depends on app type |
| templates | manual review | review | Only relevant if server-side rendering is used |

---

## 7. Test package mapping

| Source test pattern | Target test pattern | Status | Notes |
|---|---|---|---|
| controller tests | API/resource tests | renamed | Keep coverage intent |
| service tests | same | same-package | Preserve |
| repository tests | same | same-package | Preserve intent, review setup |
| MockMvc tests | HTTP/integration tests in Quarkus style | restructured | Needs manual rewrite |

### Test rule
Keep test package alignment close to production package alignment.

---

## 8. Example package map

## Source
`spring-src/customer-api-spring/src/main/java/com/bank/customer`

### Source packages
- `com.bank.customer.controller`
- `com.bank.customer.service`
- `com.bank.customer.repository`
- `com.bank.customer.config`
- `com.bank.customer.dto`
- `com.bank.customer.entity`
- `com.bank.customer.exception`

## Target
`quarkus-out/customer-api-quarkus/src/main/java/com/bank/customer`

### Target packages
- `com.bank.customer.api`
- `com.bank.customer.service`
- `com.bank.customer.repository`
- `com.bank.customer.config`
- `com.bank.customer.dto`
- `com.bank.customer.entity`
- `com.bank.customer.exception`

---

## 9. File mapping worksheet template

Use this per migrated file:

| Source file | Target file | Mapping type | Reason | Notes |
|---|---|---|---|---|
| `spring-src/customer-api-spring/src/main/java/com/bank/customer/controller/CustomerController.java` | `quarkus-out/customer-api-quarkus/src/main/java/com/bank/customer/api/CustomerResource.java` | renamed-package-and-class | Quarkus REST resource convention | preserve route path |
| `spring-src/customer-api-spring/src/main/java/com/bank/customer/service/CustomerService.java` | `quarkus-out/customer-api-quarkus/src/main/java/com/bank/customer/service/CustomerService.java` | same-package | preserve service naming | |
| `spring-src/customer-api-spring/src/main/java/com/bank/customer/config/CustomerProperties.java` | `quarkus-out/customer-api-quarkus/src/main/java/com/bank/customer/config/CustomerConfig.java` | renamed-class | migrated to config mapping style | review property prefix |

---

## 10. Restructure triggers

Only restructure packages when one of these is true:
- Spring MVC controller package should become a clearer REST API package
- source package layout is inconsistent or misleading
- source has framework-specific package names that no longer fit target
- source mixes unrelated concerns and migration would otherwise become confusing

Do not restructure just for style.

---

## 11. Red flags requiring manual review

Mark package/file mapping as manual review when:
- a file mixes controller + business logic
- a config class also performs bean wiring with complex conditions
- a repository interface depends on heavy Spring Data conventions
- a security package contains Spring-specific configuration adapters
- a client package depends on Feign, WebClient, or custom interceptors
- a test package depends heavily on Spring test slices or MockMvc
- a file name no longer reflects its responsibility after migration

---

## 12. Final rules for this workspace

- Preserve package structure where possible
- Rename only when it improves clarity or reflects a real framework change
- Prefer `controller` → `api`
- Prefer `*Controller` → `*Resource`
- Keep source-to-target traceability obvious
- Record every non-trivial rename in this file