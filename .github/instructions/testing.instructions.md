---
applyTo: "spring-src/src/test/**/*.java,quarkus-out/src/test/**/*.java,spring-src/**/src/test/**/*.java,quarkus-out/**/src/test/**/*.java"
---

# Testing migration instructions

This workspace migrates tests from Spring Boot under `spring-src/` to Quarkus under `quarkus-out/`.

## Scope rules
- Treat tests under `spring-src/` as read-only reference input
- Never modify tests under `spring-src/`
- Generate migrated tests only under `quarkus-out/`
- Keep test intent traceable from source to target

## Primary objective
Tests must prove behavior parity, not just compile.

Preserve and verify:
- route behavior
- request and response shapes
- response codes
- validation failures
- exception mapping
- transaction effects
- config-driven behavior
- security behavior where relevant
- serialization behavior

## Preferred migration direction
Prefer Quarkus-native test patterns:
- `@QuarkusTest` for application-level tests
- Quarkus-native mocking approaches such as `@InjectMock`
- Quarkus-appropriate HTTP testing style
- explicit config override strategies for tests

## Test conversion rules
- Preserve the purpose of each test
- Preserve assertion intent even if test style changes
- Prefer focused tests over overly broad rewrites
- Keep fixtures and test data understandable
- Keep test names meaningful and close to the source intent

## Spring-to-Quarkus testing guidance
- `@SpringBootTest` typically maps to `@QuarkusTest`
- `@MockBean` typically becomes Quarkus mock injection strategy
- MockMvc-style tests usually need HTTP/integration-style rewrite
- sliced Spring tests may need redesign rather than direct conversion
- config override behavior in tests must be reviewed explicitly

## Required parity checks
Every migrated feature should have tests or checks for:
- successful path
- validation failure path
- exception/error mapping path
- serialization format
- profile/config-sensitive behavior
- transaction-sensitive behavior where relevant

## High-risk test areas
Always review carefully:
- security tests
- exception handler tests
- transaction rollback tests
- lazy loading / persistence tests
- scheduled job tests
- cache behavior tests
- external client mocking/tests
- messaging tests
- tests tied to Spring test slices or MockMvc behavior

## Output requirements for test migration
For each migrated test file, provide:
1. source test file path
2. target test file path
3. test intent summary
4. changed test strategy, if any
5. gaps still not covered
6. recommended extra parity tests

## Final rule
Do not drop important assertions just to make the test easier to migrate.