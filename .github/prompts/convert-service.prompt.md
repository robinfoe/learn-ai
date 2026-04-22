---
description: Convert a Spring Boot service class into a Quarkus service bean
agent: Quarkus Generator
tools: ['edit', 'search/codebase', 'search/usages']
---

Convert the selected Spring Boot service class into a Quarkus service bean and write the result under `quarkus-out/`.

## Workspace rules
- Read source code only from `spring-src/`
- Write generated code only to `quarkus-out/`
- Do not modify files under `spring-src/`
- Keep the service contract and business behavior intact
- Do not refactor unrelated logic

## Conversion objectives
Preserve the following exactly where possible:
- public method signatures
- business rules
- transactional intent
- exception semantics
- dependency interactions
- validation and null-handling behavior
- logging intent

## Conversion guidance
When converting:
- Replace Spring service stereotypes with Quarkus/CDI equivalents
- Convert dependency injection to Quarkus/CDI style
- Preserve constructor injection intent where possible
- Convert `@Transactional` usage carefully and preserve transaction boundaries
- Do not introduce framework-driven behavior changes unless required
- Preserve domain logic exactly; avoid “cleanup refactors”
- Preserve async behavior, retry behavior, and eventing behavior if present, and flag any unclear mapping
- If the service depends on Spring-specific helpers or abstractions, identify the closest Quarkus-compatible replacement and explain it
- Keep repository, client, mapper, and utility interactions consistent with the source

## Output requirements
For every conversion, provide:
1. Source file path
2. Target file path under `quarkus-out/`
3. Converted code
4. Mapping summary for annotations, injection, and transactions
5. Any semantic or runtime risks
6. Recommended tests to confirm parity

## Review checklist
Before finalizing, verify:
- method signature parity
- transaction boundary parity
- exception behavior parity
- dependency injection parity
- side-effect parity
- logging and audit intent parity
- no accidental business logic refactor

If the source uses Spring features without a safe Quarkus equivalent, explain the gap and propose options instead of guessing.