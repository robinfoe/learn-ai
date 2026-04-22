## Petclinic Quarkus Generation Status

### Completed in this batch

1. Created Quarkus target Maven project under `quarkus-out/petclinic-quarkus`
2. Added datasource and profile configuration for H2, MySQL, and PostgreSQL
3. Migrated model, owner, and vet entities with preserved package names
4. Preserved repository signatures with Spring Data JPA compatibility
5. Added default seed data for the in-memory profile
6. Added initial migration notes in `mapping/`

### Remaining work

1. Recreate locale switching behavior driven by the `lang` query parameter and persisted user locale
2. Add Quarkus-native tests for route parity, validation parity, and repository behavior
3. Review generated output for compile issues and behavior drift
4. Tighten flash-message handling if query-parameter redirects are not acceptable for parity

### Important behavior goals

1. Preserve `/owners`, `/owners/find`, `/owners/{id}`, `/owners/{ownerId}/pets/*`, `/owners/{ownerId}/pets/{petId}/visits/new`, `/vets`, `/vets.html`, `/oups`, and `/`
2. Preserve validation constraints for owner, pet, and visit flows
3. Preserve owner, pet, visit, and vet repository semantics used by the original tests