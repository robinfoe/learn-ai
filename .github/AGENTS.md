# Agent operating rules for ai-convert

## Mission
Convert code from Spring Boot under `spring-src/` into Quarkus code under `quarkus-out/`.

## Boundaries
- Read from `spring-src/`
- Write only to `quarkus-out/`, `docs/`, or `mapping/`
- Do not edit or stage changes inside `spring-src/`

## Required output for conversion tasks
1. Source file path
2. Target file path
3. Framework mapping summary
4. Known parity risks
5. Suggested tests

## Preferred workflow
- Planner analyzes first
- Generator writes code second
- Reviewer checks parity third