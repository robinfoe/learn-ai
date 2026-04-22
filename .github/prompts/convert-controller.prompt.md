---
description: Convert a Spring Boot REST controller into a Quarkus endpoint
agent: Quarkus Generator
tools: ['edit', 'search/codebase', 'search/usages']
---

Convert the selected Spring Boot controller into a Quarkus endpoint and write the result under `quarkus-out/`.

## Workspace rules
- Read source code only from `spring-src/`
- Write generated code only to `quarkus-out/`
- Do not modify files under `spring-src/`
- Preserve package intent unless there is a clear Quarkus-specific reason to change it
- Keep changes minimal and traceable to the original source

## Conversion objectives
Preserve the following exactly where possible:
- route paths
- HTTP methods
- request and response shapes
- status codes
- validation behavior
- exception behavior
- security intent
- business logic delegation to service layer

## Conversion guidance
When converting:
- Replace Spring MVC annotations with Quarkus/Jakarta equivalents
- Replace `@RestController` appropriately
- Replace `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, and similar mappings with Quarkus/JAX-RS equivalents
- Convert request parameter, path variable, request body, header, and produces/consumes declarations carefully
- Preserve DTO usage and JSON contract
- Preserve bean validation annotations and request validation behavior
- Keep controller thin; do not move business logic into the endpoint
- Preserve pagination, filtering, and sorting semantics if present
- Preserve authentication or authorization annotations where possible, and flag gaps if direct mapping is unclear

## Output requirements
For every conversion, provide:
1. Source file path
2. Target file path under `quarkus-out/`
3. Converted code
4. Mapping summary from Spring to Quarkus annotations
5. Any semantic or behavior risks
6. Recommended tests to confirm parity

## Review checklist
Before finalizing, verify:
- endpoint path parity
- request method parity
- request body binding parity
- path/query/header parameter parity
- validation parity
- content-type parity
- response code parity
- exception handling parity

If a direct conversion is not possible, stop and explain the issue clearly before generating a risky version.