---
applyTo: "spring-src/**/application*.yml,spring-src/**/application*.yaml,spring-src/**/application*.properties,spring-src/**/*.properties,spring-src/**/*.yaml,spring-src/**/*.yml,quarkus-out/**/application*.properties,quarkus-out/**/*.properties,quarkus-out/**/*.yaml,quarkus-out/**/*.yml"
---

# Configuration migration instructions

This workspace converts Spring Boot configuration from `spring-src/` into Quarkus configuration under `quarkus-out/`.

## Scope rules
- Treat configuration under `spring-src/` as read-only reference input
- Never modify config files under `spring-src/`
- Write generated target configuration only under `quarkus-out/`
- Track key mappings in `mapping/spring-to-quarkus-map.md` or module notes

## Preferred migration direction
Prefer native Quarkus configuration patterns:
- `@ConfigMapping` for grouped typed configuration
- `@ConfigProperty` for simple injected values
- explicit Quarkus property mapping
- clear handling of profiles and environment overrides

## General config rules
- Preserve effective runtime behavior, not just file shape
- Preserve defaults
- Preserve profile-specific values
- Preserve environment override behavior
- Preserve secrets handling intent
- Never hardcode secrets
- Mark every non-trivial or uncertain property mapping explicitly

## Property migration rules
For each property:
- classify as direct mapping, renamed mapping, manual review, or removed
- preserve value semantics
- preserve override precedence where practical
- note if the target key is conceptually different rather than a simple rename

## Typed config rules
- Prefer `@ConfigMapping` for grouped related settings
- Prefer typed config over scattered string-based lookups
- Use `@ConfigProperty` for simple isolated values
- Keep config classes/interfaces named clearly and traceably

## Profile rules
- Review Spring profile behavior explicitly before migration
- Preserve effective behavior across dev, test, and prod configurations
- Do not assume profile activation semantics are identical without checking

## High-risk config areas
Always flag these for manual review:
- datasource and connection pool settings
- Hibernate ORM and schema generation settings
- transaction-related settings
- security and OAuth/OIDC settings
- SSL/TLS settings
- CORS and HTTP settings
- cache backend and TTL settings
- messaging broker settings
- health, metrics, and OpenAPI settings
- actuator-related settings
- any custom application property consumed indirectly in code

## Common mapping expectations
- map server port and HTTP settings carefully
- map datasource keys explicitly
- map ORM behavior explicitly
- split Actuator-style concerns into explicit Quarkus features where needed
- do not assume Spring `management.*` has a direct 1:1 equivalent

## Required output for config conversion
For each generated config change, provide:
1. source file path
2. target file path
3. property mapping table
4. unmapped or risky properties
5. defaults/profile review notes
6. recommended runtime checks

## Final rule
If a property cannot be mapped safely, mark it for manual review instead of inventing a replacement.