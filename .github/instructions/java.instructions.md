---
applyTo: "spring-src/**/*.java,quarkus-out/**/*.java"
---

# Java migration instructions

This workspace is for converting Spring Boot Java code from `spring-src/` into Quarkus Java code under `quarkus-out/`.

## Scope rules
- Treat all files under `spring-src/` as read-only reference input
- Never modify Java files under `spring-src/`
- Generate converted Java files only under `quarkus-out/`
- Keep source-to-target mapping explicit and traceable

## Preferred migration direction
Prefer native Quarkus patterns unless compatibility mode is clearly safer:
- Quarkus REST / Jakarta REST for HTTP endpoints
- CDI / ArC for dependency injection
- Jakarta Transactions for transactional boundaries
- Quarkus REST Client for external HTTP integrations
- Hibernate Validator / Jakarta Validation for validation

Use compatibility mode only when it materially reduces migration risk:
- Spring DI compatibility
- Spring Web compatibility
- Spring Data JPA compatibility
- Spring Scheduled compatibility

## General Java conversion rules
- Preserve business behavior first
- Keep code changes minimal and localized
- Do not refactor unrelated logic
- Preserve public method contracts where practical
- Preserve exception semantics
- Preserve logging intent
- Preserve transaction intent
- Preserve validation behavior
- Preserve serialization and DTO contracts

## Package and naming rules
- Keep package structure stable unless there is a strong reason to change it
- `controller` packages may become `api`
- `*Controller` classes may become `*Resource` if done consistently
- Keep service, repository, dto, entity, mapper, config, and exception packages stable by default
- Record non-trivial renames in `mapping/package-map.md`

## Controller and resource rules
When converting a Spring controller:
- preserve endpoint paths exactly unless explicitly changing them
- preserve HTTP methods exactly
- preserve request/response DTO shapes
- preserve media types and JSON behavior
- preserve response status behavior
- preserve validation behavior
- preserve exception behavior
- keep endpoint classes thin
- do not move business logic into the REST layer

When generating native Quarkus REST code:
- prefer Jakarta REST / Quarkus REST style
- pay special attention to default media types, especially for `String` responses
- do not silently replace complex `ResponseEntity` behavior without noting the risk

## Service rules
When converting services:
- preserve public method signatures where practical
- preserve business rules exactly
- preserve transaction boundaries and side effects
- preserve exception propagation intent
- preserve dependency interaction patterns
- avoid cleanup refactors that alter behavior

## Repository and persistence rules
- Do not change persistence style unless needed
- If using Spring Data JPA compatibility, keep repository contracts stable
- If converting to native JPA repositories, keep behavior traceable
- Preserve entity mappings unless required to change
- Review lazy loading assumptions, transaction scope, and query behavior carefully

## External client rules
- Treat `RestTemplate`, Feign, and WebClient migrations as manual-review-sensitive
- Preserve headers, auth propagation, timeouts, retries, and serialization behavior
- Prefer Quarkus REST Client in native target code

## High-risk Java patterns
Always flag these explicitly:
- `@ControllerAdvice`
- `@ExceptionHandler`
- `ResponseEntity` with non-trivial header/status logic
- Spring Security usage
- Spring AOP / aspects
- conditional bean wiring
- custom bean lifecycle tricks
- async/event-driven logic
- custom servlet filters/interceptors
- Spring Cloud patterns
- manual thread handling
- advanced transaction propagation behavior

## Required output for Java conversion
For each generated Java file, provide:
1. source file path
2. target file path
3. conversion type: native / compatibility / manual-review-assisted
4. mapping summary
5. known risks
6. recommended tests

## Final rule
If a direct and safe mapping is unclear, state the uncertainty clearly instead of guessing.