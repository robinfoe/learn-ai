# Spring PetClinic → Quarkus Conversion Runbook

This runbook is for converting `spring-src/spring-petclinic` into `quarkus-out/petclinic-quarkus` using GitHub Copilot in VS Code or Copilot CLI.

---

## 1. Workspace layout

```text
ai-convert/
├─ .github/
│  ├─ copilot-instructions.md
│  ├─ agents/
│  │  ├─ migration-planner.agent.md
│  │  ├─ quarkus-generator.agent.md
│  │  ├─ parity-reviewer.agent.md
│  │  └─ review-fixer.agent.md
│  ├─ prompts/
│  │  ├─ convert-controller.prompt.md
│  │  ├─ convert-service.prompt.md
│  │  └─ convert-config.prompt.md
│  └─ instructions/
│     ├─ java.instructions.md
│     ├─ config.instructions.md
│     ├─ testing.instructions.md
│     └─ remediation.instructions.md
├─ spring-src/
│  └─ spring-petclinic/
├─ quarkus-out/
│  └─ petclinic-quarkus/
├─ mapping/
│  ├─ spring-to-quarkus-map.md
│  ├─ dependency-map.md
│  └─ package-map.md
└─ RUNBOOK.md
```

---

## 2. Rules

- `spring-src/` is read-only
- never modify files under `spring-src/`
- generate target code only under `quarkus-out/petclinic-quarkus`
- use `.github/copilot-instructions.md` and `mapping/*.md`
- preserve:
  - routes
  - validation
  - status codes
  - DTO contracts
  - transaction intent
  - configuration behavior

---

## 3. Create the Quarkus target project

Run this from inside `ai-convert/quarkus-out`:

```bash
quarkus create app org.springframework.samples:petclinic-quarkus \
  --extension='rest-jackson,hibernate-orm,jdbc-h2,hibernate-validator,smallrye-openapi,cache' \
  --no-code
```

Minimal version:

```bash
quarkus create app org.springframework.samples:petclinic-quarkus --no-code
```

---

## 4. Recommended conversion strategy

Do not start with the whole repo immediately.

Preferred order:
1. analyze one module
2. convert one module
3. review one module
4. fix one module
5. repeat

Suggested first module:
- `vet`

Then:
- `owner`
- `pet`
- `visit`

Avoid first:
- global security
- custom exception frameworks
- advanced scheduling
- messaging
- custom Spring infrastructure

---

## 5. VS Code workflow

Open `ai-convert/` as the workspace root.

Then in VS Code:
1. open Copilot Chat
2. switch to Agent mode
3. choose one of:
   - Migration Planner
   - Quarkus Generator
   - Parity Reviewer
   - Review Fixer
4. paste the prompts below

---

## 6. Planner prompt

Use with **Migration Planner**.

```text
Analyze the Spring PetClinic project in spring-src/spring-petclinic and prepare a Quarkus migration plan for quarkus-out/petclinic-quarkus.

Rules:
- Treat spring-src as read-only
- Write nothing to spring-src
- Use mapping/*.md and .github/copilot-instructions.md
- Prefer native Quarkus patterns unless compatibility is safer

Return:
1. module-by-module migration order
2. source-to-target file mapping
3. dependency changes
4. config changes
5. risky areas
6. tests needed
```

---

## 7. Whole-project generator prompt

Use with **Quarkus Generator** if attempting the full repo.

```text
Convert the entire Spring PetClinic project from spring-src/spring-petclinic into quarkus-out/petclinic-quarkus.

Rules:
- Do not modify spring-src
- Generate code only under quarkus-out/petclinic-quarkus
- Preserve routes, validation, status codes, DTO contracts, transaction intent, and configuration behavior
- Prefer native Quarkus patterns unless compatibility mapping is clearly safer
- Keep source-to-target mapping traceable
- Record important mapping decisions in mapping/ if needed

For each converted area, provide:
1. source path
2. target path
3. mapping summary
4. risks
5. tests to run
```

---

## 8. Safer module-by-module generator prompt

Use with **Quarkus Generator**.

```text
Convert the vet module from spring-src/spring-petclinic into quarkus-out/petclinic-quarkus.

Scope:
- all files related to vets
- related service, repository, DTO, config, and tests if needed

Rules:
- Do not modify spring-src
- Generate target code only under quarkus-out/petclinic-quarkus
- Preserve behavior
- Keep changes small and traceable

Return:
1. source-to-target mapping
2. converted files
3. dependency changes
4. config changes
5. parity risks
6. missing tests
```

---

## 9. Controller-only prompt

Use with **Quarkus Generator** or `convert-controller.prompt.md`.

```text
Convert this Spring controller into Quarkus:

spring-src/spring-petclinic/src/main/java/org/springframework/samples/petclinic/vet/VetController.java

Write output to:
quarkus-out/petclinic-quarkus/src/main/java/org/springframework/samples/petclinic/vet/api/VetResource.java

Rules:
- preserve routes
- preserve request and response contracts
- preserve validation
- preserve status codes
- do not modify spring-src

Also provide:
- Spring to Quarkus annotation mapping
- semantic risks
- recommended parity tests
```

---

## 10. Service prompt

Use with **Quarkus Generator** or `convert-service.prompt.md`.

```text
Convert this Spring service into Quarkus:

spring-src/spring-petclinic/src/main/java/org/springframework/samples/petclinic/vet/VetService.java

Write output under:
quarkus-out/petclinic-quarkus/src/main/java/org/springframework/samples/petclinic/vet/service/

Rules:
- preserve business logic
- preserve transaction intent
- preserve method behavior
- do not modify spring-src

Also provide:
- injection and transaction mapping
- semantic risks
- recommended tests
```

---

## 11. Config prompt

Use with **Quarkus Generator** or `convert-config.prompt.md`.

```text
Convert the Spring PetClinic configuration into Quarkus configuration.

Source:
spring-src/spring-petclinic/src/main/resources/

Target:
quarkus-out/petclinic-quarkus/src/main/resources/

Rules:
- do not modify spring-src
- preserve effective runtime behavior
- preserve defaults and profile behavior
- preserve H2 local-dev behavior where applicable
- never hardcode secrets

Return:
1. target config files
2. property mapping table
3. unmapped properties
4. manual review items
5. runtime checks to perform
```

---

## 12. Reviewer prompt

Use with **Parity Reviewer**.

```text
Review the generated Quarkus PetClinic output against the Spring source.

Source:
spring-src/spring-petclinic

Target:
quarkus-out/petclinic-quarkus

Check for:
- route mismatches
- request/response contract drift
- validation drift
- exception handling drift
- transaction boundary drift
- config drift
- missing tests

Return:
1. safe mappings
2. risky differences
3. missing files
4. missing tests
5. recommended fixes
```

---

## 13. Review fixer prompt

Use with **Review Fixer**.

```text
Take the reviewer findings below and fix the generated Quarkus target code under quarkus-out/petclinic-quarkus.

Rules:
- do not modify spring-src
- apply the smallest safe fix
- preserve traceability to source
- explain each fix briefly

Reviewer findings:
[paste findings here]

Return:
1. issue fixed
2. target file changed
3. fix applied
4. remaining risk
5. tests to run
```

---

## 14. One-shot VS Code prompt

Use only if you want a broad attempt.

```text
Analyze, convert, review, and fix the entire Spring PetClinic project from spring-src/spring-petclinic into quarkus-out/petclinic-quarkus.

Workflow:
1. analyze the source and create a migration plan
2. convert module by module
3. review for parity drift, config gaps, and missing tests
4. fix the reviewer findings
5. summarize remaining risks

Rules:
- treat spring-src as read-only
- write only under quarkus-out/petclinic-quarkus
- use mapping/*.md and .github/copilot-instructions.md
- preserve routes, validation, status codes, DTO contracts, transaction intent, and configuration behavior
- keep source-to-target mapping explicit
```

---

## 15. Copilot CLI workflow

Run commands from the `ai-convert/` root.

### Planner
```bash
copilot --agent=migration-planner --allow-all --prompt "Analyze the Spring PetClinic project in spring-src/spring-petclinic and prepare a Quarkus migration plan for quarkus-out/petclinic-quarkus. Treat spring-src as read-only."
```

### Module generator
```bash
copilot --agent=quarkus-generator --allow-all --prompt "Convert the vet module from spring-src/spring-petclinic into quarkus-out/petclinic-quarkus. Do not modify spring-src. Preserve behavior."
```

### Whole-project generator
```bash
copilot --agent=quarkus-generator --allow-all --prompt "Convert the entire Spring PetClinic project from spring-src/spring-petclinic into quarkus-out/petclinic-quarkus. Treat spring-src as read-only. Preserve routes, validation, status codes, DTO contracts, transaction intent, and configuration behavior."
```

### Reviewer
```bash
copilot --agent=parity-reviewer --allow-all --prompt "Review the generated Quarkus PetClinic output against the Spring source and list behavior drift, risks, and missing tests."
```

### Review fixer
```bash
copilot --agent=review-fixer --allow-all --prompt "Take the reviewer findings and fix the generated Quarkus target code under quarkus-out/petclinic-quarkus. Do not modify spring-src."
```

---

## 16. Full one-command CLI attempt

Use only if you want a large autonomous run.

```bash
copilot --autopilot --allow-all --prompt "Analyze, convert, review, and fix the entire Spring PetClinic project from spring-src/spring-petclinic into quarkus-out/petclinic-quarkus. Treat spring-src as read-only. Write only under quarkus-out/petclinic-quarkus. Use mapping/*.md and .github/copilot-instructions.md. Preserve routes, validation, status codes, DTO contracts, transaction intent, and configuration behavior."
```

---

## 17. Recommended execution order

Best practical order:

### Phase 1
- run planner on `vet`

### Phase 2
- run generator on `vet`

### Phase 3
- run reviewer on `vet`

### Phase 4
- run review fixer on `vet`

### Phase 5
- re-run reviewer on `vet`

### Phase 6
- move to `owner`, `pet`, `visit`

---

## 18. Definition of done for each module

A module is only considered done when:

- source-to-target file mapping is recorded
- target code is generated under `quarkus-out/`
- config changes are mapped
- reviewer findings are addressed
- remaining risks are documented
- tests are added or listed
- build/test checks are run on the target project

---

## 19. Notes

- prefer module-by-module conversion over whole-repo conversion
- keep all source code in `spring-src/` untouched
- keep all generated code in `quarkus-out/`
- update `mapping/` whenever a non-trivial framework choice is made
- use `Review Fixer` only after `Parity Reviewer` has identified concrete issues

---

## 20. Suggested first run

Start with this exact prompt in VS Code using **Migration Planner**:

```text
Analyze the vet module in spring-src/spring-petclinic and prepare a Quarkus migration plan for quarkus-out/petclinic-quarkus.

Rules:
- Treat spring-src as read-only
- Use mapping/*.md and .github/copilot-instructions.md
- Preserve behavior

Return:
1. source-to-target file mapping
2. dependency changes
3. config changes
4. risks
5. tests needed
```
