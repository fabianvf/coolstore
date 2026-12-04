# Migration Plan

## Goal
Migrate the CoolStore monolith persistence layer from Java EE 7/JBoss EAP 7.4 to Quarkus (latest).

## Source → Target
Java EE 7 / JBoss EAP 7.4 → Quarkus (latest)

## Scope
- Files affected: 4
- Estimated complexity: Medium
- Hardest areas: Datasource configuration migration, JPA persistence unit conversion to Quarkus properties

## Key Decisions Applied

1. **Configuration approach**: Migrate JBoss datasource JNDI lookup from `java:jboss/datasources/CoolstoreDS` to Quarkus properties-based configuration in `application.properties`. This is the standard Quarkus pattern.

2. **Flyway integration**: Quarkus has native Flyway support via the `quarkus-flyway` extension. Keep existing SQL migration files unchanged as they are dialect-agnostic; only the trigger mechanism changes from JBoss configuration to Quarkus properties.

3. **JPA/Hibernate**: Quarkus uses Hibernate ORM 6.x by default via `quarkus-hibernate-orm-jpa` extension. No code changes needed for entities as they use standard JPA annotations already compatible with Hibernate 6.x.

4. **Persistence unit removal**: Eliminate `persistence.xml` as Quarkus auto-scans entities and uses properties-based configuration. This is a breaking change but standard for Quarkus.

## Approach

The persistence layer migration follows these phases:

1. **Phase 1: Build Configuration** — Update pom.xml to add Quarkus BOM and replace Java EE dependencies with Quarkus extensions (Hibernate ORM, JDBC drivers, Flyway).

2. **Phase 2: Persistence Configuration** — Remove `persistence.xml` and create `application.properties` with Quarkus-specific datasource, JPA, and Flyway configuration.

3. **Phase 3: Verify** — Ensure entities and datasource configuration work with Quarkus runtime.

## Steps

### Step 1: COMPLEX — Update pom.xml with Quarkus BOM and dependencies
- Phase: Build Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Add Quarkus BOM import in `<dependencyManagement>` section (before or after existing properties)
    - Replace Java EE dependencies (`javax:javaee-web-api`, `javax:javaee-api`, `org.jboss.spec.javax.jms`, `org.jboss.spec.javax.rmi`) with Quarkus extensions:
        - `io.quarkus:quarkus-hibernate-orm-jpa` (replaces Java EE JPA)
        - `io.quarkus:quarkus-jdbc-postgresql` (database driver for PostgreSQL)
        - `io.quarkus:quarkus-flyway` (database migrations)
        - `io.quarkus:quarkus-rest-jackson` (REST endpoints, replaces JAX-RS and JMS is deferred)
        - `io.quarkus:quarkus-cdi` (CDI, already used in source)
    - Update maven compiler source/target from 1.8 to 11 (Quarkus minimum requirement)
    - Add Quarkus maven plugin: `io.quarkus:quarkus-maven-plugin`
    - Remove/update Flyway version to let Quarkus manage it (or pin to compatible version)
- Why: Quarkus uses a different dependency model with extensions and BOM. Java EE artifacts are not compatible with Quarkus runtime.
- Depends on: none
- Verify: `mvn compile` succeeds without ClassNotFoundException on javax.persistence or other Java EE classes; Quarkus extensions resolve cleanly

### Step 2: Remove Java EE persistence.xml
- Phase: Persistence Configuration
- File: src/main/resources/META-INF/persistence.xml
- Action: DELETE
- What to do: Delete this file entirely. Quarkus does not use persistence.xml; it auto-discovers JPA entities and uses application.properties for configuration.
- Why: Quarkus runtime does not read persistence.xml. Configuration via properties is the standard pattern.
- Depends on: Step 1
- Verify: File no longer exists in the repository

### Step 3: Create Quarkus application.properties with datasource and JPA configuration
- Phase: Persistence Configuration
- File: src/main/resources/application.properties
- Action: CREATE
- What to do: Create file with the following configuration:
    ```properties
    # Datasource configuration (PostgreSQL)
    quarkus.datasource.db-kind=postgresql
    quarkus.datasource.username=postgresUser
    quarkus.datasource.password=postgresPW
    quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/postgresDB
    
    # JPA/Hibernate configuration
    quarkus.hibernate-orm.database.generation=none
    quarkus.hibernate-orm.log.sql=false
    quarkus.hibernate-orm.log.format-sql=true
    quarkus.hibernate-orm.log.use-sql-comments=true
    quarkus.hibernate-orm.jdbc.statement-fetch-size=100
    
    # Flyway configuration
    quarkus.flyway.migrate-at-start=true
    quarkus.flyway.baseline-on-migrate=true
    ```
- Why: Quarkus uses properties for all configuration. This replaces the JBoss datasource JNDI lookup and persistence.xml JPA properties. Database generation is set to "none" to let Flyway control schema creation.
- Depends on: Step 1
- Verify: File exists and contains all required properties; `mvn quarkus:dev` does not fail on datasource lookup

### Step 4: Verify JPA entities are Quarkus-compatible
- Phase: Persistence Configuration
- File: src/main/java/com/redhat/coolstore/model/CatalogItemEntity.java
- Action: VERIFY (no modification needed)
- What to do: Inspect the file and confirm:
    - `@Entity`, `@Table`, `@Column`, `@Id` annotations use `javax.persistence.*` package (they do)
    - Relationships (`@OneToOne`, `@PrimaryKeyJoinColumn`) follow standard JPA patterns (they do)
    - No Hibernate-specific annotations outside the standard set
    - File requires no changes; Quarkus Hibernate 6.x supports all these annotations
- Why: JPA entities written for Java EE are fully compatible with Quarkus Hibernate ORM. No translation needed.
- Depends on: none
- Verify: Entity class compiles cleanly with Quarkus dependencies; `mvn compile` succeeds

### Step 5: Verify InventoryEntity is Quarkus-compatible
- Phase: Persistence Configuration
- File: src/main/java/com/redhat/coolstore/model/InventoryEntity.java
- Action: VERIFY (no modification needed)
- What to do: Inspect the file and confirm:
    - Standard JPA annotations (`@Entity`, `@Table`, `@Id`, `@Column`, `@UniqueConstraint`)
    - `@XmlRootElement` is from JAXB (compatible with Quarkus via REST support)
    - No code changes required
- Why: This entity is already written to JPA standards and will work without modification.
- Depends on: none
- Verify: Entity class compiles cleanly; `mvn compile` succeeds

### Step 6: Verify Resources.java CDI producer is Quarkus-compatible
- Phase: Persistence Configuration
- File: src/main/java/com/redhat/coolstore/persistence/Resources.java
- Action: VERIFY (may need minor update)
- What to do: Inspect the file and confirm:
    - `@PersistenceContext` annotation for EntityManager injection (standard JPA)
    - CDI producer method `@Produces` and `@Dependent` scope
    - In Quarkus, `@PersistenceContext` works for injecting EntityManager. However, verify that this pattern works. If needed, an alternative is to use `@Inject EntityManager` with Quarkus default EntityManager bean.
    - Likely no changes needed; this is a standard CDI producer pattern Quarkus supports.
- Why: Quarkus supports standard JPA/CDI patterns for EntityManager injection. The Resources class follows best practices.
- Depends on: Steps 2, 3
- Verify: Class compiles and CDI container can inject EntityManager; test with `mvn compile`

### Step 7: Verify Flyway migration files are compatible
- Phase: Persistence Configuration
- File: src/main/resources/db/migration/V1_1__CreateSchema.sql
- Action: VERIFY (no modification needed)
- What to do: Confirm file exists and contains SQL that is dialect-compatible with PostgreSQL. No changes needed to SQL files themselves.
- Why: Flyway migration files are dialect-agnostic and will work with Quarkus Flyway extension configured for PostgreSQL.
- Depends on: Steps 2, 3
- Verify: File exists; Flyway executes migrations on startup without errors

### Step 8: Verify second Flyway migration file
- Phase: Persistence Configuration
- File: src/main/resources/db/migration/V1_2__AddInitialData.sql
- Action: VERIFY (no modification needed)
- What to do: Confirm file exists and contains valid SQL for PostgreSQL.
- Why: Both migration files are needed for full schema and data initialization.
- Depends on: Steps 2, 3
- Verify: File exists; Flyway executes without errors

## Verification

### Build
```bash
mvn clean compile
```

### Test (if applicable)
Persistence layer tests (if they exist):
```bash
mvn test
```

### Blackbox / Runtime Verification
1. Start PostgreSQL container (as per README.md):
   ```bash
   podman run --name myPostgresDb \
      -p 5432:5432 \
      -e POSTGRES_USER=postgresUser \
      -e POSTGRES_PASSWORD=postgresPW \
      -e POSTGRES_DB=postgresDB \
      -d postgres
   ```

2. Start Quarkus in dev mode:
   ```bash
   mvn quarkus:dev
   ```

3. Verify that:
   - Application starts without persistence/datasource errors
   - Flyway migrations execute (check logs for "Flyway completed successfully")
   - Entities are loaded and EntityManager is injectable
   - ProductService can query CatalogItemEntity and InventoryEntity without errors

## Notes

1. **JNDI datasource removal**: The JBoss JNDI datasource `java:jboss/datasources/CoolstoreDS` is replaced with Quarkus properties. Ensure that any code relying on JNDI lookup is updated to use CDI injection instead.

2. **EntityManager injection pattern**: The Resources.java CDI producer uses `@PersistenceContext` which is standard. In Quarkus, the EntityManager bean is auto-managed and can be injected via `@Inject EntityManager` throughout the application. The producer pattern will continue to work but may be redundant. Future refactoring can simplify this.

3. **Database credentials in properties**: The configuration includes hardcoded credentials for demonstration. In production, use environment variables or Quarkus config profiles (e.g., `%prod.quarkus.datasource.password=${DB_PASSWORD}`).

4. **Minimal scope**: This plan covers only the persistence layer (entities, datasources, JPA, Flyway). REST endpoints, EJB services, and Message-Driven Beans are out of scope and will be addressed in subsequent phases.

5. **Backward compatibility**: The SQL migration files, entities, and business logic do not change structurally. Only the configuration and dependency model are updated.
