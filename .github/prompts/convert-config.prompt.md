---
description: Convert Spring Boot configuration files and config bindings into Quarkus configuration
agent: Quarkus Generator
tools: ['edit', 'search/codebase', 'search/usages']
---

Convert the selected Spring Boot configuration into Quarkus configuration and write the result under `quarkus-out/`.

## Workspace rules
- Read source configuration only from `spring-src/`
- Write generated output only to `quarkus-out/`
- Do not modify files under `spring-src/`
- Preserve configuration intent and runtime behavior
- Keep property mapping explicit and easy to review

## Conversion objectives
Preserve the following exactly where possible:
- effective runtime values
- profile behavior
- environment variable intent
- default values
- externalized configuration behavior
- feature toggles
- datasource, messaging, cache, security, and server settings semantics

## Conversion guidance
When converting:
- Map Spring Boot `application.yml` or `application.properties` keys to Quarkus configuration keys
- Convert profile-specific configuration carefully
- Preserve default values and override behavior
- Convert `@ConfigurationProperties`, `@Value`, and related config-binding usage to Quarkus-compatible config patterns
- Flag every property that has no direct Quarkus equivalent
- Separate direct mappings from manual-review mappings
- Preserve secrets handling intent; do not hardcode secrets
- Preserve port, context path, datasource, JPA, logging, health, metrics, messaging, and security-related behavior where applicable
- If behavior differs between frameworks, explain it explicitly

## Output requirements
For every conversion, provide:
1. Source file path
2. Target file path under `quarkus-out/`
3. Converted configuration
4. Property mapping table from Spring keys to Quarkus keys
5. Unmapped or risky properties
6. Recommended tests or runtime checks to confirm parity

## Review checklist
Before finalizing, verify:
- profile parity
- default value parity
- env override parity
- datasource and connection settings parity
- server port and context path parity
- logging behavior parity
- security-related setting parity
- feature toggle parity

If a property cannot be mapped safely, do not invent a replacement. Mark it clearly for manual review.