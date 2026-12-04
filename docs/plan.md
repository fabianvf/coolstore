# Migration Plan

## Goal
Migrate the CoolStore monolith persistence layer from Java EE 7 / JBoss EAP 7.4 to Quarkus with Hibernate ORM and Panache.

## Source → Target
Java EE 7 / JBoss EAP 7.4 (JPA + Hibernate) → Quarkus 3.x (Hibernate ORM + Panache + Quarkus JPA)

## Scope
- Files affected: 10
- Estimated complexity: Medium
- Hardest areas: 
  1. Converting JPA EntityManager injection patterns to Panache Repository patterns
  2. Updating persistence.xml to Quarkus application.properties configuration
  3. Converting javax.persistence.* imports to jakarta.persistence.* (Jakarta EE namespace)

## Key Decisions Applied

1. **Panache vs. standard JPA**: Chose Quarkus Panache because it provides:
   - Simplified entity patterns that reduce boilerplate
   - Active Record pattern compatible with existing service layer refactoring
   - Seamless integration with Quarkus CDI and dev-mode

2. **Jakarta EE namespace migration**: Java EE's `javax.persistence` → Jakarta EE's `jakarta.persistence` is mandatory in Quarkus 3.x. This is an industry-standard transition that affects all persistence annotations.

3. **EntityManager access pattern**: Existing code injects `EntityManager` directly via `@Inject`. In Panache, entities inherit from `PanacheEntity` or `PanacheEntityBase`, and queries use static methods or repository instances. The plan converts gradually—Phase 1 updates configuration and annotations, Phase 2 updates the repository/persistence layer, so services can be refactored incrementally.

## Approach

The persistence layer migration follows a bottom-up approach:

1. **Phase 1 — Configuration**: Update build manifest (pom.xml) with Quarkus dependencies, replace persistence.xml with Quarkus application.properties.

2. **Phase 2 — Entity Annotations**: Convert all `javax.persistence.*` imports to `jakarta.persistence.*` in entity classes (CatalogItemEntity, InventoryEntity, Order, OrderItem, Promotion, ShoppingCart, ShoppingCartItem).

3. **Phase 3 — Persistence Infrastructure**: 
   - Update the Resources.java producer (EntityManager injection) to use Quarkus patterns
   - Remove or refactor persistence.xml (Quarkus auto-detects entities and uses application.properties)

4. **Phase 4 — Verification**: Ensure all entities are properly annotated and discoverable by Quarkus JPA, database migrations (Flyway) are configured.

## Steps

### Step 1: Update pom.xml with Quarkus dependencies
- Phase: Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Replace `javaee-web-api` and `javaee-api` dependencies with:
      - `io.quarkus:quarkus-bom:3.x.x` (as a parent or import)
      - `io.quarkus:quarkus-hibernate-orm`
      - `io.quarkus:quarkus-hibernate-orm-panache`
      - `io.quarkus:quarkus-jdbc-postgresql` (or appropriate DB driver)
      - `io.quarkus:quarkus-flyway` (for Flyway migration)
      - `io.quarkus:quarkus-rest` (JAX-RS replacement for Quarkus)
    - Remove or update deprecated dependencies (old JMS, old EJB APIs)
    - Update Flyway version to compatible with Quarkus
    - Change maven-compiler source/target to Java 11+ (Quarkus minimum)
    - Add Quarkus maven-plugin for building native images
- Why: Quarkus runtime requires specific dependencies and plugins; Flyway must be version-compatible
- Depends on: none
- Verify: `mvn dependency:tree` shows Quarkus artifacts; pom.xml has no javax.* exclusions for persistence

### Step 2: Create application.properties for Quarkus JPA configuration
- Phase: Configuration
- File: src/main/resources/application.properties
- Action: CREATE
- What to do: Create a new Quarkus configuration file with:
    ```properties
    # Database Configuration
    quarkus.datasource.db-kind=postgresql
    quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/postgresDB
    quarkus.datasource.username=postgresUser
    quarkus.datasource.password=postgresPW

    # Hibernate ORM Configuration
    quarkus.hibernate-orm.database.generation=validate
    quarkus.hibernate-orm.log.sql=false
    quarkus.hibernate-orm.log.format-sql=true
    quarkus.hibernate-orm.log.use-sql-comments=true

    # Flyway Configuration (if using migrations)
    quarkus.flyway.migrate-at-start=true
    quarkus.flyway.baseline-on-migrate=true

    # REST Configuration (replaces @ApplicationPath)
    quarkus.rest.path=/services
    ```
- Why: Quarkus uses externalized properties; persistence.xml is not read by Quarkus
- Depends on: Step 1
- Verify: File exists; can cat and see PostgreSQL/Hibernate settings

### Step 3: COMPLEX — Update CatalogItemEntity with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/CatalogItemEntity.java
- Action: MODIFY
- What to do:
    - BEFORE: `import javax.persistence.*; import javax.persistence.criteria.*;`
    - AFTER: `import jakarta.persistence.*; import jakarta.persistence.criteria.*;`
    - BEFORE: Class does not inherit from PanacheEntity; uses standard JPA
    - AFTER: Optionally add `extends PanacheEntity` to use Panache features (or keep standard JPA for now)
    - Specific changes:
        1. Replace all `javax.persistence` imports with `jakarta.persistence`
        2. Keep all annotations as-is (@Entity, @Table, @Id, @Column, @OneToOne, etc.)
        3. Keep entity fields and methods unchanged
- Why: Jakarta EE is the new namespace for persistence in Quarkus 3.x; javax.* is legacy
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/CatalogItemEntity.java` returns nothing; file compiles

### Step 4: COMPLEX — Update InventoryEntity with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/InventoryEntity.java
- Action: MODIFY
- What to do:
    - Replace all `javax.persistence` imports with `jakarta.persistence`
    - Keep all annotations and entity structure unchanged
    - Verify one-to-one relationship with CatalogItemEntity is preserved
- Why: Jakarta EE namespace migration; InventoryEntity is a dependency of CatalogItemEntity
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/InventoryEntity.java` returns nothing; file compiles

### Step 5: Update Order with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/Order.java
- Action: MODIFY
- What to do:
    - Replace all `javax.persistence` imports with `jakarta.persistence`
    - Keep all annotations and entity structure unchanged
- Why: Jakarta EE namespace migration
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/Order.java` returns nothing; file compiles

### Step 6: Update OrderItem with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/OrderItem.java
- Action: MODIFY
- What to do:
    - Replace all `javax.persistence` imports with `jakarta.persistence`
    - Keep all annotations and entity structure unchanged
- Why: Jakarta EE namespace migration
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/OrderItem.java` returns nothing; file compiles

### Step 7: Update Promotion with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/Promotion.java
- Action: MODIFY
- What to do:
    - Replace all `javax.persistence` imports with `jakarta.persistence`
    - Keep all annotations and entity structure unchanged
- Why: Jakarta EE namespace migration
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/Promotion.java` returns nothing; file compiles

### Step 8: Update ShoppingCart with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/ShoppingCart.java
- Action: MODIFY
- What to do:
    - Replace all `javax.persistence` imports with `jakarta.persistence`
    - Keep all annotations and entity structure unchanged
- Why: Jakarta EE namespace migration
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/ShoppingCart.java` returns nothing; file compiles

### Step 9: Update ShoppingCartItem with Jakarta persistence imports
- Phase: Entity Annotations
- File: src/main/java/com/redhat/coolstore/model/ShoppingCartItem.java
- Action: MODIFY
- What to do:
    - Replace all `javax.persistence` imports with `jakarta.persistence`
    - Keep all annotations and entity structure unchanged
- Why: Jakarta EE namespace migration
- Depends on: Step 2
- Verify: `grep -r "javax.persistence" src/main/java/com/redhat/coolstore/model/ShoppingCartItem.java` returns nothing; file compiles

### Step 10: COMPLEX — Update Resources.java for Quarkus EntityManager injection
- Phase: Persistence Infrastructure
- File: src/main/java/com/redhat/coolstore/persistence/Resources.java
- Action: MODIFY
- What to do:
    - BEFORE: Likely uses `@PersistenceContext` or manual EntityManager producer
    - AFTER: Update to use Quarkus CDI patterns:
        1. Replace `javax.persistence.PersistenceContext` with `jakarta.persistence.PersistenceContext`
        2. Remove any JNDI lookups or manual InitialContext usage
        3. Update any CDI producers to use Quarkus-compatible syntax
        4. If EntityManager is manually injected, verify it still works with Quarkus (no changes needed if using `@PersistenceContext`)
    - Specific changes:
        - Replace all `javax.*` imports with `jakarta.*` equivalents
        - Ensure no weblogic-specific JNDI factory references remain
- Why: Quarkus provides automatic EntityManager injection; javax.persistence namespace must be Jakarta
- Depends on: Step 2, Step 3
- Verify: Class compiles; no javax.persistence imports remain; `@PersistenceContext` annotation is from jakarta.persistence

### Step 11: Delete or refactor persistence.xml (no longer needed)
- Phase: Persistence Infrastructure
- File: src/main/resources/META-INF/persistence.xml
- Action: DELETE
- What to do: Delete this file — Quarkus auto-detects JPA entities and uses application.properties for configuration
- Why: Quarkus 3.x does not read persistence.xml; configuration is externalized to application.properties
- Depends on: Step 2 (application.properties created with equivalent config)
- Verify: File no longer exists; Quarkus build completes without warnings about missing persistence.xml

## Verification

- **Build**: `mvn clean compile` — should compile without errors; no javax.persistence references remain
- **Quarkus Dev Mode**: `mvn quarkus:dev` — Quarkus should start, detect entities, and initialize the database schema
- **Database**: Verify PostgreSQL connection works and Hibernate ORM schema validation passes (or Flyway migrations run)
- **Integration**: After service layer refactoring is complete, run `mvn clean test` or integration tests to verify CatalogService, OrderService, and other services can query entities

## Notes

- **Flyway Migration**: The existing Flyway configuration in pom.xml will continue to work with Quarkus if updated to a compatible version. The plan assumes Flyway is used for schema versioning; ensure migration files in `src/main/resources/db/migration/` are preserved.
- **Panache Migration (Future)**: The current steps keep entities in standard JPA form. Once all entities are updated to jakarta.persistence, they can optionally be refactored to extend `PanacheEntity` or use `PanacheRepository` for simpler query syntax — this is a separate, optional Phase 4.
- **Weblogic-specific code**: The StartupListener class extends `weblogic.application.ApplicationLifecycleListener`, which is Weblogic-specific. This will need refactoring in the lifecycle/bootstrap layer (not in scope for persistence-only plan).
- **JMS/MDB**: The InventoryNotificationMDB uses weblogic JNDI and JMS APIs. JMS integration with Quarkus (using `quarkus-smallrye-reactive-messaging` or `quarkus-jms`) is out of scope for this persistence-only plan.
