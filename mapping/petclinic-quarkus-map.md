## Spring Petclinic to Quarkus Mapping

Source: spring-src/spring-petclinic
Target: quarkus-out/petclinic-quarkus

### Conversion type

- Mixed `native` and `compatibility`
- Native for JPA entities, REST/Qute web layer, validation, and bootstrap
- Compatibility for Spring Data repository interfaces via `quarkus-spring-data-jpa`

### Initial generated files

- Maven build converted to Quarkus BOM and plugin
- Default, MySQL, and PostgreSQL datasource profiles mapped into `application.properties`
- Core domain entities migrated under the original package names
- Repository contracts preserved under Spring Data JPA compatibility
- Seed dataset generated in `import.sql` for default H2 startup parity
- Native Quarkus resources and Qute templates generated for welcome, owner, pet, visit, vet, and error flows
- JSON `/vets` wrapper preserved through the `Vets` response model

### Known risks

- Locale switching via `lang` parameter is still not implemented in this target batch
- Cache statistics parity is not yet mapped one-for-one from Spring JCache
- MySQL and PostgreSQL profile runtime validation still needs executable verification
- Flash attributes are approximated with redirect query parameters rather than session-backed flash scope

### Recommended checks

- Boot default profile and verify owner and vet seed data
- Boot with `%mysql` and `%postgres` profiles against local databases
- Run owner and pet form scenarios after route generation is complete