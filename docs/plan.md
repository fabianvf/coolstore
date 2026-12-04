# Migration Plan: Persistence Layer

## Goal
Migrate the persistence layer from Java EE 7 / JBoss EAP 7.4 to Quarkus, converting JPA entity management, datasource configuration, and database migration setup to Quarkus standards.

## Source → Target
Java EE 7 / Hibernate on JBoss EAP 7.4 → Quarkus with Hibernate ORM and PostgreSQL

## Scope
- Files affected: 8 files total
  - 4 JPA entity classes (models)
  - 1 EntityManager producer (CDI)
  - 1 database migration startup (Flyway)
  - 1 persistence configuration file
  - 1 build manifest (pom.xml)
- Estimated complexity: **Medium**
- Hardest areas:
  1. Converting `@PersistenceContext` injection pattern to Quarkus CDI + Hibernate
  2. Replacing JBoss-specific datasource lookup with Quarkus properties-based configuration
  3. Converting Flyway bootstrap from EJB `@Startup` singleton to Quarkus automatic schema management

## Key Decisions Applied

1. **Database Migration Tool**: Retained Flyway for schema management (Quarkus has built-in Flyway support via `quarkus-flyway`). The existing SQL migration files remain unchanged.

2. **Datasource Configuration**: Replaced JNDI lookup (`java:jboss/datasources/CoolstoreDS`) with Quarkus property-based configuration in `application.properties`. This is Quarkus's standard datasource management pattern.

3. **Persistence Unit**: Converted from explicit `persistence.xml` to Quarkus auto-configuration. Quarkus automatically detects JPA entities on the classpath and manages the persistence unit, eliminating the need for the XML descriptor.

4. **EntityManager Access**: Replaced `@PersistenceContext` injection with Quarkus CDI patterns:
   - For injecting `EntityManager` directly: use `@Inject EntityManager` (Quarkus provides this automatically)
   - Removed the custom `Resources` producer class as Quarkus handles EntityManager production natively

5. **Database Startup**: Replaced JBoss `@Singleton @Startup` EJB pattern with Quarkus Flyway automatic execution. Quarkus runs Flyway migrations on application startup when the extension is present, eliminating the need for custom startup classes.

6. **Dependencies**: 
   - Swapped `javax.persistence` → `jakarta.persistence` (Quarkus uses Jakarta EE)
   - Swapped `org.jboss.spec` JMS/RMI specs → Quarkus equivalents (not needed for persistence layer)
   - Added Quarkus BOM and specific extensions: `quarkus-hibernate-orm`, `quarkus-jdbc-postgresql`, `quarkus-flyway`

## Approach

**Phase 1: Build Configuration**
- Update `pom.xml` to use Quarkus BOM and add persistence-related extensions
- Remove Java EE dependencies that Quarkus doesn't use

**Phase 2: Persistence Configuration**
- Create `application.properties` with datasource connection details and Hibernate settings
- Delete or archive `persistence.xml` (no longer needed in Quarkus)

**Phase 3: JPA Entity Models**
- Update all entity classes: replace `javax.persistence.*` imports with `jakarta.persistence.*`
- Minimal code changes; entity structure remains the same

**Phase 4: Persistence Infrastructure**
- Replace `Resources.java` EntityManager producer (Quarkus provides this automatically)
- Remove `DataBaseMigrationStartup.java` (Quarkus Flyway extension handles schema migrations automatically)

## Steps

### Step 1: Update pom.xml with Quarkus BOM and extensions
- Phase: Build Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Replace the entire `<dependencyManagement>` section (if present) or add it with Quarkus BOM
    - Replace `javaee-web-api` and `javaee-api` dependencies with Quarkus equivalents
    - Remove `jboss-jms-api_2.0_spec` and `jboss-rmi-api_1.0_spec` (not needed for persistence)
    - Keep `flyway-core` but let Quarkus manage it via `quarkus-flyway`
    - Add these extensions under `<dependencies>`:
      - `quarkus-hibernate-orm` (JPA/Hibernate)
      - `quarkus-jdbc-postgresql` (PostgreSQL driver)
      - `quarkus-flyway` (database migrations)
    - Update `maven-compiler-plugin` source/target to Java 11+ (Quarkus minimum)
    - Add `quarkus-maven-plugin` to `<build><plugins>`
- Why: Quarkus uses a different dependency model (BOM-based) and requires explicit extensions for functionality. The old Java EE / JBoss dependencies are not compatible.
- Depends on: none
- Verify: 
  - `mvn clean compile` completes without dependency resolution errors
  - Quarkus extensions are listed in final classpath

### Step 2: Create Quarkus application.properties configuration
- Phase: Persistence Configuration
- File: src/main/resources/application.properties
- Action: CREATE
- What to do: Create a new file with the following content:
  ```properties
  # Quarkus application name
  quarkus.application.name=coolstore-monolith
  
  # PostgreSQL Datasource Configuration
  quarkus.datasource.db-kind=postgresql
  quarkus.datasource.username=postgresUser
  quarkus.datasource.password=postgresPW
  quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/postgresDB
  
  # Hibernate ORM Configuration
  quarkus.hibernate-orm.database.generation=validate
  quarkus.hibernate-orm.log.sql=false
  quarkus.hibernate-orm.log.format-sql=true
  quarkus.hibernate-orm.log.use-sql-comments=true
  quarkus.hibernate-orm.jdbc.statement-fetch-size=20
  
  # Flyway Database Migration
  quarkus.flyway.migrate-at-start=true
  ```
- Why: Quarkus uses externalized configuration via `application.properties`. This replaces both the JNDI datasource lookup and the Hibernate properties from `persistence.xml`. The configuration is environment-friendly (can be overridden via environment variables or config maps in containers).
- Depends on: Step 1
- Verify: 
  - File exists at `src/main/resources/application.properties`
  - Properties follow Quarkus naming conventions (`quarkus.*`)

### Step 3: COMPLEX — Update CatalogItemEntity with Jakarta Persistence imports
- Phase: JPA Entity Models
- File: src/main/java/com/redhat/coolstore/model/CatalogItemEntity.java
- Action: MODIFY
- What to do:
    - Replace `import javax.persistence.*;` with `import jakarta.persistence.*;`
    - No structural changes to the class definition or annotations
    - Specific changes:
        1. Remove: `import javax.persistence.*;`
        2. Add: `import jakarta.persistence.*;`
- Why: Quarkus uses Jakarta EE (the evolution of Java EE), which uses the `jakarta.*` namespace instead of `javax.*`. This is a simple import replacement with no logic changes.
- Depends on: Step 1
- Verify: 
  - `javac` compiles without errors
  - No `javax.persistence` imports remain in the file
  - File contains only `jakarta.persistence` imports

### Step 4: COMPLEX — Update InventoryEntity with Jakarta Persistence imports
- Phase: JPA Entity Models
- File: src/main/java/com/redhat/coolstore/model/InventoryEntity.java
- Action: MODIFY
- What to do:
    - Replace individual `import javax.persistence.*;` statements with `import jakarta.persistence.*;`
    - Also replace `import javax.xml.bind.annotation.XmlRootElement;` with `import jakarta.xml.bind.annotation.XmlRootElement;`
    - No structural changes to the entity itself
    - Specific changes:
        1. Remove: 
           - `import javax.persistence.Column;`
           - `import javax.persistence.Entity;`
           - `import javax.persistence.Id;`
           - `import javax.persistence.Table;`
           - `import javax.persistence.UniqueConstraint;`
           - `import javax.xml.bind.annotation.XmlRootElement;`
        2. Add:
           - `import jakarta.persistence.Column;`
           - `import jakarta.persistence.Entity;`
           - `import jakarta.persistence.Id;`
           - `import jakarta.persistence.Table;`
           - `import jakarta.persistence.UniqueConstraint;`
           - `import jakarta.xml.bind.annotation.XmlRootElement;`
- Why: Quarkus uses Jakarta EE namespace. XML binding (JAXB) is also under `jakarta.xml.bind` in Quarkus.
- Depends on: Step 1
- Verify: 
  - File compiles without errors
  - No `javax.` imports remain
  - Annotation behavior unchanged (same `@Entity`, `@Table`, etc.)

### Step 5: COMPLEX — Update Order entity with Jakarta Persistence imports
- Phase: JPA Entity Models
- File: src/main/java/com/redhat/coolstore/model/Order.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*;` with `import jakarta.persistence.*;`
    - No structural changes to mappings or logic
    - Specific changes:
        1. Remove all individual `javax.persistence` imports
        2. Add all individual `jakarta.persistence` imports
- Why: Namespace migration to Jakarta EE, as required by Quarkus.
- Depends on: Step 1
- Verify: 
  - Compiles successfully
  - `@Entity`, `@GeneratedValue`, `@OneToMany`, cascade and fetch strategies all work as before

### Step 6: COMPLEX — Update OrderItem entity with Jakarta Persistence imports
- Phase: JPA Entity Models
- File: src/main/java/com/redhat/coolstore/model/OrderItem.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*;` with `import jakarta.persistence.*;`
    - No structural changes
    - Specific changes:
        1. Remove all `javax.persistence` imports
        2. Add equivalent `jakarta.persistence` imports
- Why: Consistency with other entities; Quarkus requires Jakarta EE.
- Depends on: Step 1
- Verify: 
  - Compiles without errors
  - All JPA annotations remain functional

### Step 7: Delete persistence.xml (no longer needed)
- Phase: Persistence Configuration
- File: src/main/resources/META-INF/persistence.xml
- Action: DELETE
- What to do: Delete this file entirely. Quarkus auto-detects JPA entities on the classpath and automatically creates a persistence unit.
- Why: Quarkus eliminates the need for explicit `persistence.xml` configuration. All settings are now in `application.properties`.
- Depends on: Step 2
- Verify: 
  - File no longer exists
  - No build errors or missing persistence unit warnings

### Step 8: Delete DataBaseMigrationStartup.java (Flyway is automatic in Quarkus)
- Phase: Persistence Configuration
- File: src/main/java/com/redhat/coolstore/utils/DataBaseMigrationStartup.java
- Action: DELETE
- What to do: Delete this entire class. Quarkus Flyway extension automatically runs migrations on startup when configured.
- Why: 
  - Quarkus `quarkus-flyway` extension automatically discovers migration files in `db/migration` directory
  - Runs migrations during application startup without needing a custom EJB startup singleton
  - Configuration is now via `application.properties` (`quarkus.flyway.migrate-at-start=true`)
- Depends on: Step 2
- Verify: 
  - File no longer exists
  - Flyway migration files (`V1_1__CreateSchema.sql`, `V1_2__AddInitialData.sql`) remain unchanged and in place
  - Quarkus application starts and reports successful Flyway migration in logs

### Step 9: Delete Resources.java EntityManager producer (Quarkus provides this natively)
- Phase: Persistence Infrastructure
- File: src/main/java/com/redhat/coolstore/persistence/Resources.java
- Action: DELETE
- What to do: Delete this entire class. Quarkus CDI automatically provides `EntityManager` as a bean.
- Why: 
  - Quarkus Hibernate ORM extension registers `EntityManager` as a CDI bean automatically
  - Classes can inject `EntityManager` directly with `@Inject private EntityManager em;`
  - Custom producers are no longer needed
  - This reduces boilerplate and aligns with Quarkus conventions
- Depends on: Step 1
- Verify: 
  - File no longer exists
  - Other classes that inject `EntityManager` (e.g., `CatalogService`) continue to work via automatic CDI injection

## Verification

### Build
```bash
mvn clean compile
```
- Should complete without compilation errors
- All entity classes compile with Jakarta imports
- Quarkus extensions resolve correctly

### Database Migrations
Verify Flyway migration files are still in place:
```bash
ls -la src/main/resources/db/migration/
```
Should show:
- `V1_1__CreateSchema.sql`
- `V1_2__AddInitialData.sql`

### Application Startup (Blackbox Test)
1. Ensure PostgreSQL is running:
   ```bash
   podman run --name postgres-test \
     -p 5432:5432 \
     -e POSTGRES_USER=postgresUser \
     -e POSTGRES_PASSWORD=postgresPW \
     -e POSTGRES_DB=postgresDB \
     -d postgres
   ```

2. Build and run Quarkus application:
   ```bash
   mvn clean package -DskipTests
   java -jar target/quarkus-app/quarkus-run.jar
   ```

3. Verify persistence layer is working:
   - Check logs for successful Flyway migration output: `Flyway configured and ready for use`
   - Application should start without persistence/database errors
   - No warnings about missing `persistence.xml`

4. Verify entity detection (optional, via code inspection):
   - Quarkus should auto-detect all JPA entities in `com.redhat.coolstore.model` package
   - Database tables (`PRODUCT_CATALOG`, `INVENTORY`, `ORDERS`, `ORDER_ITEMS`) should be created from migration SQL

## Notes

- **Migration Files**: The existing Flyway migration files (`V1_1__CreateSchema.sql` and `V1_2__AddInitialData.sql`) require NO changes. They work as-is with Quarkus Flyway.

- **Serialization**: The `serialVersionUID` fields in entities are still needed for Java serialization compatibility, even in Quarkus. Keep them unchanged.

- **Connection Pool**: Quarkus uses Agroal as the default connection pooling library. Configuration is automatic; no additional setup needed beyond datasource properties.

- **Transaction Management**: Quarkus handles JTA transactions automatically via the Narayana extension (included by default). The `@PersistenceContext` injection pattern is replaced with standard `@Inject EntityManager`, which works within Quarkus's transaction boundaries.

- **Future Steps**: This plan covers only the persistence layer. Subsequent migration phases (services, REST endpoints, messaging) will depend on this layer's successful migration. Services that use `EntityManager` will need to update their injection patterns from custom producers to direct `@Inject`.

- **XML Serialization**: `InventoryEntity` has `@XmlRootElement`. This continues to work with Jakarta XML Binding (JAXB), which is included in Quarkus via the `quarkus-resteasy-jaxb` extension (if REST endpoints are later migrated).
