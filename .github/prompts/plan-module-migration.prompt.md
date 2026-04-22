---
description: Convert a Spring controller into a Quarkus endpoint
agent: Quarkus Generator
tools: ['edit', 'search/codebase', 'search/usages']
---

Convert the selected Spring controller into Quarkus and write the result under `quarkus-out/`.

Requirements:
- preserve routes and HTTP methods
- preserve request and response schema
- preserve validation and error behavior
- preserve business logic
- do not edit source files in `spring-src/`
- provide source-to-target path mapping
- list any parity risks