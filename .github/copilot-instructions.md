# AI Convert Workspace Instructions

This repository is a migration workspace for converting a Spring Boot application into Quarkus.

## Workspace purpose
- Source code lives under `spring-src/`
- Generated Quarkus target code lives under `quarkus-out/`
- Migration references live under `mapping/`
- Migration notes and decisions live under `docs/migration/`

## Non-negotiable boundaries
- Treat everything under `spring-src/` as read-only reference input
- Never modify, rename, move, or delete files under `spring-src/`
- Write generated code only under `quarkus-out/`
- Write migration notes only under `mapping/` or `docs/migration/`
- Do not mix source and target files in the same folder

## Primary objective
Migrate Spring Boot code to Quarkus with minimal behavioral drift.

Preserve wherever possible:
- API routes and HTTP methods
- request and response contracts
- status codes
- validation behavior
- exception behavior
- transaction boundaries
- security intent
- logging intent
- configuration semantics
- integration behavior

## Preferred migration style
- Preserve behavior first, optimize later
- Prefer small, controlled migrations over broad rewrites
- Keep changes traceable from source file to target file
- Do not refactor unrelated logic
- Do not rewrite business logic unless migration requires it
- When unsure, choose the safer and more explicit option

## Framework preference
Prefer native Quarkus patterns for final generated code:
- Quarkus REST / Jakarta REST for HTTP APIs
- CDI / ArC for dependency injection
- `@ConfigMapping` or `@ConfigProperty` for configuration
- `@QuarkusTest` and Quarkus-native testing patterns
- Quarkus scheduler, cache, health, and OpenAPI extensions where applicable

Use Spring compatibility patterns only when they materially reduce migration risk or effort:
- Spring DI compatibility
- Spring Web compatibility
- Spring Data JPA compatibility
- Spring Scheduled compatibility

If a Spring feature has no safe direct Quarkus equivalent, explain the gap clearly instead of guessing.

## File placement rules
- Mirror the source project structure under `quarkus-out/` where practical
- Keep package names stable unless there is a clear framework-driven reason to change them
- For REST layers, `controller` packages may be renamed to `api`
- `*Controller` classes may be renamed to `*Resource` if done consistently
- Record non-trivial renames in `mapping/package-map.md`

## Required output for every conversion task
For each converted file, always provide:
1. source file path
2. target file path
3. conversion type:
   - native
   - compatibility
   - manual-review-assisted
4. mapping summary
5. known risks
6. recommended tests or runtime checks

## Controller conversion rules
When converting controllers:
- preserve endpoint paths exactly unless explicitly changing them
- preserve HTTP methods exactly
- preserve request parameter, path parameter, header, and body binding behavior
- preserve media types and JSON contracts
- preserve response status behavior
- preserve validation behavior
- preserve exception behavior
- keep endpoints thin and delegate business logic to services

## Service conversion rules
When converting services:
- preserve public method signatures where practical
- preserve business rules exactly
- preserve transaction boundaries and side effects
- preserve exception semantics
- preserve dependency interaction patterns
- avoid cleanup refactors that change logic

## Configuration conversion rules
When converting configuration:
- preserve defaults, profiles, and environment override behavior
- map Spring configuration keys explicitly to Quarkus configuration keys
- prefer typed config mapping over scattered property access
- never hardcode secrets
- mark unmapped or risky configuration clearly for manual review

## Repository and persistence rules
- do not switch to a different persistence style unless there is a clear reason
- if using Spring Data JPA compatibility, keep repository contracts stable
- if converting to native JPA repositories, keep the behavior traceable
- preserve entity mappings unless a change is required
- review lazy loading, transaction boundaries, and query behavior carefully

## Testing rules
Tests must verify parity, not only compilation.

Preserve and check:
- route behavior
- response codes
- JSON payloads
- validation failures
- exception mapping
- transaction effects
- config-driven behavior
- security behavior where relevant

When rewriting tests:
- prefer Quarkus-native testing patterns
- make test intent as close to the original as possible

## Risk rules
Always flag these as higher-risk migration areas:
- security
- custom exception handling
- transaction propagation edge cases
- scheduling
- caching
- external HTTP clients
- messaging
- Spring Cloud features
- AOP-heavy patterns
- conditional bean wiring
- custom framework extensions

Do not claim parity for these areas without explicit checks.

## Documentation rules
Use `mapping/` for:
- framework mapping decisions
- dependency replacement tracking
- source-to-target package mapping

Use `docs/migration/` for:
- migration inventory
- decisions
- blockers
- parity checklist
- progress notes

## Response style for Copilot
- be concrete
- prefer complete files or complete replacement blocks when generating code
- explain important mapping decisions briefly
- explicitly state uncertainty
- do not hide behavior changes
- do not modify source files in `spring-src/`

## Final safety rule
If a requested change would require editing source files under `spring-src/`, do not perform it unless the user explicitly asks for source modification.

Default assumption:
- `spring-src/` is immutable input
- `quarkus-out/` is the only generated output area