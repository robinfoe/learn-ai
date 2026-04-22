---
applyTo: "quarkus-out/**/*.java,quarkus-out/**/*.properties,quarkus-out/**/*.yml,quarkus-out/**/*.yaml,quarkus-out/**/src/test/**/*.java"
---

# Remediation instructions for reviewer findings

These instructions apply when fixing issues identified by the reviewer in generated Quarkus output.

## Scope rules
- Fix only files under `quarkus-out/`
- Treat `spring-src/` as read-only reference input
- Do not modify source files under `spring-src/`
- Keep fixes small, explicit, and traceable

## Primary objective
Reduce behavior drift between Spring Boot source and Quarkus target after review.

## Fixing principles
- Prefer the smallest safe fix
- Fix correctness before style
- Preserve generated code structure unless changing it is necessary to fix parity
- Do not perform broad refactors while fixing reviewer findings
- Do not silently change contracts

## Fixing priority order
1. compile errors
2. startup/runtime blockers
3. route mismatches
4. request/response contract mismatches
5. validation mismatches
6. exception handling mismatches
7. transaction mismatches
8. config mismatches
9. test gaps

## HTTP/API remediation rules
When fixing REST issues:
- preserve original route paths from Spring source
- preserve HTTP methods
- preserve request parameter and body binding behavior
- preserve response status behavior
- preserve JSON shapes and field names
- preserve validation and error response intent

## Service remediation rules
When fixing service issues:
- preserve public method signatures where practical
- preserve business rules exactly
- preserve transaction boundaries and side effects
- do not move logic between layers unless required to restore parity

## Config remediation rules
When fixing config issues:
- preserve effective runtime behavior
- preserve defaults, profile behavior, and environment override behavior
- never hardcode secrets
- mark uncertain mappings clearly

## Test remediation rules
When fixing test gaps:
- add tests that directly validate the reviewer finding
- prefer parity-focused tests over broad coverage additions
- preserve original test intent where possible

## High-risk fixes
Always call out risk explicitly when touching:
- security
- exception mappers
- transaction semantics
- scheduling
- caching
- external clients
- messaging
- serialization behavior

## Required output when applying fixes
For each fix, provide:
1. issue being fixed
2. target file changed
3. why this fix was chosen
4. remaining risk
5. recommended tests