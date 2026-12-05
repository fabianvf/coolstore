# Migration Plan

## Goal
Migrate the CoolStore monolith from Java EE 7 / JBoss EAP 7.4 to Quarkus, focusing on the persistence layer and core infrastructure.

## Source → Target
Java EE 7 / JBoss EAP 7.4 → Quarkus 3.x (LTS)

## Scope
- Files affected: 30 Java source files, 4 configuration files (pom.xml, web.xml, beans.xml, persistence.xml)
- Estimated complexity: **Medium**
- Hardest areas:
  1. JMS message-driven bean (MDB) refactoring — requires conversion from legacy JMS listeners to Quarkus Messaging with SmallRye
  2. Persistence configuration — moving from JBoss JNDI/datasource injection to Quarkus persistence properties
  3. Namespace migration — all javax.* imports → jakarta.* (Jakarta EE compliance)

## Key Decisions Applied
1. **Quarkus Persistence Extension**: Using `quarkus-hibernate-orm` with `quarkus-jdbc-postgresql` for database access, replacing JBoss datasource JNDI lookup.
2. **Quarkus Messaging (SmallRye)**: Replacing legacy JMS topic subscription in `InventoryNotificationMDB` with Quarkus reactive messaging annotations.
3. **CDI Scope Mapping**: `@SessionScoped` → `@RequestScoped` (Quarkus lacks stateful session scope in native mode; will migrate to stateless design or use alternative caching).
4. **Configuration**: Using `application.properties` for all Quarkus configuration; retiring `web.xml` and `beans.xml` (Quarkus auto-detects CDI beans).
5. **Build System**: Keeping Maven but upgrading to Quarkus BOM and plugins.

## Approach

**Phase 1: Build Configuration**
- Replace pom.xml with Quarkus parent BOM and dependencies
- Create Quarkus application.properties for database and JMS configuration

**Phase 2: Namespace Migration**
- Update all javax.* imports to jakarta.* (Jakarta EE)
- Update all javax.persistence.*, javax.enterprise.*, javax.ws.rs.* references
- Update all javax.inject.* annotations

**Phase 3: Persistence Layer**
- Update Resources.java to use Quarkus EntityManager injection
- Create persistence.xml compatible with Quarkus Hibernate
- Ensure JPA entity annotations use jakarta.persistence

**Phase 4: Messaging & Services**
- Refactor InventoryNotificationMDB to use Quarkus Messaging
- Remove legacy WebLogic JNDI and JMS lookup code
- Update service classes to remove session-scoped state

**Phase 5: Web & API Layer**
- Remove web.xml (Quarkus auto-configures)
- Update REST endpoints with jakarta.ws.rs imports
- Migrate REST Application configuration if needed

**Phase 6: Cleanup**
- Remove beans.xml (CDI auto-discovery enabled in Quarkus)
- Remove legacy configuration files
- Verify build and runtime configuration

## Steps

### Step 1: Update pom.xml with Quarkus BOM and dependencies
- Phase: Build Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Add Quarkus BOM import in `<dependencyManagement>`
    - Replace javax.javaee-web-api and javaee-api with `quarkus-bom`
    - Add Quarkus extensions: `quarkus-resteasy-reactive-jsonb`, `quarkus-hibernate-orm`, `quarkus-jdbc-postgresql`, `quarkus-messaging-kafka` (or `quarkus-artemis-jms` for JMS)
    - Add Flyway dependency: `quarkus-flyway`
    - Update maven-compiler-plugin to Java 11+ (Quarkus minimum)
    - Remove system-scoped audit-logging-library dependency (handle separately or use Maven central)
    - Update maven-war-plugin to `quarkus-maven-plugin` for building Quarkus native/fast-jar
- Why: Quarkus uses a different dependency model and build toolchain; JBoss EAP dependencies are incompatible
- Depends on: none
- Verify: `mvn dependency:tree` runs without errors; Quarkus libraries present in dependency tree

### Step 2: Create application.properties for Quarkus configuration
- Phase: Build Configuration
- File: src/main/resources/application.properties
- Action: CREATE
- What to do:
    - Add datasource configuration for PostgreSQL:
      ```
      quarkus.datasource.db-kind=postgresql
      quarkus.datasource.username=postgresUser
      quarkus.datasource.password=postgresPW
      quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/postgresDB
      ```
    - Add Hibernate ORM configuration:
      ```
      quarkus.hibernate-orm.database.generation=update
      quarkus.hibernate-orm.log.sql=true
      ```
    - Add Flyway configuration:
      ```
      quarkus.flyway.migrate-at-start=true
      quarkus.flyway.baseline-on-migrate=true
      ```
    - Add Keycloak/OIDC configuration (placeholder, to be completed later):
      ```
      quarkus.oidc.auth-server-url=http://localhost:8081/realms/eap
      quarkus.oidc.client-id=coolstore
      ```
    - Add REST path:
      ```
      quarkus.resteasy.path=/services
      ```
- Why: Quarkus uses externalized property-based configuration instead of JNDI lookups and XML deployment descriptors
- Depends on: Step 1
- Verify: File exists with all required properties; application starts without datasource lookup errors

### Step 3: Create persistence.xml for Quarkus JPA
- Phase: Persistence Layer
- File: src/main/resources/META-INF/persistence.xml
- Action: CREATE
- What to do:
    - Create minimal persistence.xml defining a persistence unit named "default"
    - Point to Quarkus datasource (JDBC URL from application.properties)
    - Include JPA entity classes in `<class>` tags or use `<exclude-unlisted-classes>false</exclude-unlisted-classes>`
    - Set Hibernate dialect to `org.hibernate.dialect.PostgreSQLDialect`
    - Example:
      ```xml
      <?xml version="1.0" encoding="UTF-8"?>
      <persistence version="2.2" 
                   xmlns="http://xmlns.jcp.org/xml/ns/persistence"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
                   http://xmlns.jcp.org/xml/ns/persistence/persistence_2_2.xsd">
        <persistence-unit name="default" transaction-type="RESOURCE_LOCAL">
          <exclude-unlisted-classes>false</exclude-unlisted-classes>
          <properties>
            <property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect"/>
          </properties>
        </persistence-unit>
      </persistence>
      ```
- Why: Quarkus Hibernate ORM requires a persistence unit definition to bootstrap JPA
- Depends on: Step 1, Step 2
- Verify: `mvn quarkus:dev` starts without JPA initialization errors

### Step 4: Update all Java files — migrate javax.* to jakarta.* namespaces
- Phase: Namespace Migration
- File: src/main/java/com/redhat/coolstore/**/*.java (all 30 files)
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
    - Replace all `import javax.enterprise.context.*` with `import jakarta.enterprise.context.*`
    - Replace all `import javax.enterprise.inject.*` with `import jakarta.enterprise.inject.*`
    - Replace all `import javax.inject.*` with `import jakarta.inject.*`
    - Replace all `import javax.ws.rs.*` with `import jakarta.ws.rs.*`
    - Replace all `import javax.jms.*` with `import jakarta.jms.*` (temporary, will be replaced with Quarkus Messaging)
    - Replace all `@javax.` annotations with `@jakarta.` (e.g., `@javax.Entity` → `@jakarta.Entity`)
    - Execute this as a batch find-replace across all files
- Why: Jakarta EE 9+ (and Quarkus 3.x) use jakarta namespace; javax is deprecated and not supported
- Depends on: Step 1
- Verify: No compilation errors; all javax imports removed: `grep -r "javax\." src/main/java | grep import` returns empty

### Step 5: COMPLEX — Update persistence producer in Resources.java
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/persistence/Resources.java
- Action: MODIFY
- What to do:
    - BEFORE: Uses `@PersistenceContext` annotation with JNDI-based EntityManager injection from application server
    - AFTER: Use Quarkus native EntityManager injection via CDI
    - Specific changes:
        1. Keep `@Dependent` scope (or change to `@ApplicationScoped` for singleton)
        2. Replace `@PersistenceContext private EntityManager em;` with direct `@Inject private EntityManager em;`
        3. Remove producer method `getEntityManager()` — Quarkus injects EntityManager directly into CDI beans
        4. If the producer is used elsewhere in codebase, convert those sites to inject EntityManager directly
    - Example:
      ```java
      package com.redhat.coolstore.persistence;
      
      import jakarta.enterprise.context.Dependent;
      import jakarta.inject.Inject;
      import jakarta.persistence.EntityManager;
      
      @Dependent
      public class Resources {
          @Inject
          private EntityManager em;
          
          public EntityManager getEntityManager() {
              return em;
          }
      }
      ```
- Why: Quarkus Hibernate ORM provides automatic EntityManager beans; JNDI lookup and @PersistenceContext are not needed
- Depends on: Step 1, Step 3, Step 4
- Verify: Code compiles; EntityManager is injectable in all services

### Step 6: COMPLEX — Refactor InventoryNotificationMDB to use Quarkus Messaging
- Phase: Messaging & Services
- File: src/main/java/com/redhat/coolstore/service/InventoryNotificationMDB.java
- Action: MODIFY
- What to do:
    - BEFORE: Implements `MessageListener`, manually manages `TopicConnection`, `TopicSession`, uses WebLogic JNDI factory and RNDC lookup
    - AFTER: Use Quarkus Messaging (SmallRye) with reactive annotations
    - Specific changes:
        1. Remove `implements MessageListener`
        2. Remove all JNDI/WebLogic context setup (JNDI_FACTORY, JMS_FACTORY, TOPIC constants, `getInitialContext()`, `init()`, `close()` methods)
        3. Replace `onMessage(Message)` method with a method annotated with `@Incoming("orders")` returning `void` or `Uni<Void>`
        4. Replace manual `TopicConnection`, `TopicSession` lifecycle with Quarkus Messaging channel configuration
        5. Add `application.properties` configuration for the messaging channel (see Step 7)
        6. Remove `weblogic.jndi.WLInitialContextFactory` and all WebLogic-specific code
    - Example new structure:
      ```java
      package com.redhat.coolstore.service;
      
      import com.redhat.coolstore.model.Order;
      import com.redhat.coolstore.utils.Transformers;
      import jakarta.inject.Inject;
      import org.eclipse.microprofile.reactive.messaging.Incoming;
      import org.eclipse.microprofile.reactive.messaging.Message;
      import java.util.concurrent.CompletionStage;
      
      public class InventoryNotificationMDB {
          
          private static final int LOW_THRESHOLD = 50;
          
          @Inject
          private CatalogService catalogService;
          
          @Incoming("orders")
          public void onMessage(Message<String> message) {
              try {
                  String orderStr = message.getPayload();
                  Order order = Transformers.jsonToOrder(orderStr);
                  order.getItemList().forEach(orderItem -> {
                      var catalogItem = catalogService.getCatalogItemById(orderItem.getProductId());
                      int old_quantity = catalogItem.getInventory().getQuantity();
                      int new_quantity = old_quantity - orderItem.getQuantity();
                      if (new_quantity < LOW_THRESHOLD) {
                          System.out.println("Inventory for item " + orderItem.getProductId() 
                              + " is below threshold (" + LOW_THRESHOLD + "), contact supplier!");
                      } else {
                          orderItem.setQuantity(new_quantity);
                      }
                  });
                  message.ack();
              } catch (Exception e) {
                  System.err.println("An exception occurred: " + e.getMessage());
                  e.printStackTrace();
              }
          }
      }
      ```
- Why: Quarkus Messaging (SmallRye Reactive Messaging) replaces legacy JMS listeners with modern reactive streams; WebLogic JNDI is not supported
- Depends on: Step 1, Step 4
- Verify: Code compiles; no WebLogic or JNDI imports remain

### Step 7: Add Quarkus Messaging configuration to application.properties
- Phase: Messaging & Services
- File: src/main/resources/application.properties
- Action: MODIFY
- What to do:
    - Add channel configuration for the "orders" messaging channel:
      ```
      mp.messaging.incoming.orders.connector=smallrye-kafka
      mp.messaging.incoming.orders.topic=orders
      mp.messaging.incoming.orders.bootstrap.servers=localhost:9092
      mp.messaging.incoming.orders.group.id=coolstore-inventory
      mp.messaging.incoming.orders.auto.offset.reset=earliest
      ```
    - Alternatively, if using Apache Artemis (JMS-compatible):
      ```
      mp.messaging.incoming.orders.connector=smallrye-jms
      mp.messaging.incoming.orders.destination=topic/orders
      ```
    - Add Kafka or Artemis broker connection details
- Why: Quarkus Messaging requires externalized channel configuration
- Depends on: Step 2, Step 6
- Verify: `application.properties` has messaging channel configured; app connects to message broker on startup

### Step 8: Update OrderServiceMDB similarly to InventoryNotificationMDB
- Phase: Messaging & Services
- File: src/main/java/com/redhat/coolstore/service/OrderServiceMDB.java
- Action: MODIFY
- What to do:
    - Follow the same pattern as Step 6
    - Replace `implements MessageListener` with `@Incoming("orders")` method
    - Remove WebLogic JNDI and manual JMS connection setup
    - Remove `init()`, `close()`, `onMessage()` and replace with reactive incoming handler
- Why: Consistent conversion of all MDBs to Quarkus Messaging
- Depends on: Step 1, Step 4, Step 6
- Verify: Code compiles; no WebLogic or manual JMS setup code remains

### Step 9: Migrate remaining service classes — update javax imports and CDI scopes
- Phase: Namespace Migration
- File: src/main/java/com/redhat/coolstore/service/*.java (CatalogService, PromoService, ShippingService, etc.)
- Action: MODIFY
- What to do:
    - Update all imports from `javax.*` to `jakarta.*`
    - Review and update CDI scope annotations: replace `@SessionScoped` with `@RequestScoped` or `@ApplicationScoped` as appropriate
    - Ensure no JNDI lookups remain (use `@Inject` instead)
    - Remove any JBoss-specific annotations or configurations
- Why: Namespace migration and CDI scope update for Quarkus compatibility
- Depends on: Step 4
- Verify: All service files compile with jakarta imports; no javax imports remain

### Step 10: Migrate REST endpoint classes — update javax.ws.rs imports
- Phase: Web & API Layer
- File: src/main/java/com/redhat/coolstore/rest/*.java (CartEndpoint, OrderEndpoint, ProductEndpoint, RestApplication)
- Action: MODIFY
- What to do:
    - Update all `javax.ws.rs.*` imports to `jakarta.ws.rs.*`
    - Update `@Path`, `@Produces`, `@Consumes`, `@GET`, `@POST`, `@DELETE`, etc. annotations (namespace change only)
    - Update `@SessionScoped` to `@RequestScoped` or refactor to stateless design
    - Ensure RestApplication still uses `@ApplicationPath("/services")` (now `@jakarta.ws.rs.ApplicationPath`)
- Why: REST framework namespace migration to Jakarta EE
- Depends on: Step 4
- Verify: All REST files compile; `/services` path is accessible

### Step 11: Remove web.xml deployment descriptor
- Phase: Web & API Layer
- File: src/main/webapp/WEB-INF/web.xml
- Action: DELETE
- What to do: Delete the file — Quarkus does not use XML-based web.xml deployment descriptors
- Why: Quarkus auto-detects REST endpoints via annotations; web.xml is not needed
- Depends on: Step 10
- Verify: File no longer exists; REST endpoints still accessible

### Step 12: Remove beans.xml CDI descriptor
- Phase: Cleanup
- File: src/main/webapp/WEB-INF/beans.xml
- Action: DELETE
- What to do: Delete the file — Quarkus enables CDI bean discovery automatically
- Why: Quarkus 3.x auto-enables CDI; beans.xml is redundant
- Depends on: none
- Verify: File no longer exists; CDI beans are discovered and injected correctly

### Step 13: Update all entity classes to use jakarta.persistence
- Phase: Namespace Migration
- File: src/main/java/com/redhat/coolstore/model/*.java (Order, OrderItem, Product, CatalogItemEntity, etc.)
- Action: MODIFY
- What to do:
    - Update all `import javax.persistence.*` to `import jakarta.persistence.*`
    - Update all persistence annotations: `@Entity`, `@Table`, `@Column`, `@Id`, `@GeneratedValue`, `@OneToMany`, `@ManyToOne`, `@JoinColumn`, etc.
    - Verify no changes needed to entity logic
- Why: JPA namespace migration to Jakarta EE
- Depends on: Step 4
- Verify: All entity files compile with jakarta imports; `mvn compile` succeeds

### Step 14: Update all model and utility classes — namespace migration
- Phase: Namespace Migration
- File: src/main/java/com/redhat/coolstore/**/*.java (all remaining model, utility, and miscellaneous classes)
- Action: MODIFY
- What to do:
    - Update all remaining `javax.*` imports to `jakarta.*`
    - Focus on: `javax.inject.*` → `jakarta.inject.*`, `javax.enterprise.*` → `jakarta.enterprise.*`
    - Remove any JBoss-specific imports (e.g., `org.jboss.*` that may be EAP-specific)
- Why: Complete namespace migration for full Jakarta EE compliance
- Depends on: Step 4
- Verify: `grep -r "javax\." src/main/java | grep import` returns empty; all imports are jakarta or standard

### Step 15: Verify build compilation
- Phase: Build Configuration
- File: N/A
- Action: N/A
- What to do: Run `mvn clean compile` to verify all source files compile without errors
- Why: Catch any remaining import or structural issues before runtime testing
- Depends on: Step 1, Step 4, Step 9, Step 10, Step 13, Step 14
- Verify: Build succeeds with no compilation errors

### Step 16: Update Flyway migration configuration if needed
- Phase: Persistence Layer
- File: src/main/resources/db/migration/* (if exists)
- Action: REVIEW / MODIFY
- What to do:
    - Verify Flyway migration scripts exist in `src/main/resources/db/migration/`
    - Ensure scripts are compatible with PostgreSQL
    - If scripts use JBoss-specific SQL dialects, convert to standard PostgreSQL
- Why: Quarkus Flyway extension requires migrations to be in correct location
- Depends on: Step 2
- Verify: Migration scripts are present and valid SQL

### Step 17: Create docker-compose.yml for local development (optional but recommended)
- Phase: Build Configuration
- File: docker-compose.yml
- Action: CREATE
- What to do:
    - Create docker-compose.yml to spin up PostgreSQL and message broker (Kafka or Artemis)
    - Example:
      ```yaml
      version: '3'
      services:
        postgres:
          image: postgres:14
          environment:
            POSTGRES_USER: postgresUser
            POSTGRES_PASSWORD: postgresPW
            POSTGRES_DB: postgresDB
          ports:
            - "5432:5432"
        
        kafka:
          image: confluentinc/cp-kafka:latest
          environment:
            KAFKA_BROKER_ID: 1
            KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
            KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
            KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
          ports:
            - "9092:9092"
          depends_on:
            - zookeeper
        
        zookeeper:
          image: confluentinc/cp-zookeeper:latest
          environment:
            ZOOKEEPER_CLIENT_PORT: 2181
      ```
- Why: Simplifies local development; developers can spin up all dependencies with `docker-compose up`
- Depends on: none
- Verify: `docker-compose up` starts all services; services are accessible at configured ports

### Step 18: Verify build and runtime
- Phase: Build Configuration
- File: N/A
- Action: N/A
- What to do:
    - Run `mvn clean quarkus:dev` to start Quarkus in development mode
    - Verify that the application starts without errors
    - Check logs for datasource connection and CDI bean discovery
    - Optionally, verify message listener connects to Kafka/Artemis
- Why: Ensure all configuration and code changes work together at runtime
- Depends on: Step 1, Step 2, Step 3, Step 15
- Verify: Application starts successfully; logs show Quarkus boot sequence completed; datasource connected

## Verification

**Build:**
```bash
mvn clean compile
mvn clean quarkus:dev
```

**Test (if applicable):**
```bash
mvn test
```

**Blackbox:**
If the README includes run instructions:
1. Start PostgreSQL: `docker-compose up postgres`
2. Start Quarkus: `mvn quarkus:dev`
3. Verify REST endpoints respond: `curl http://localhost:8080/services/product`
4. Verify shopping cart operations work (add item, checkout)
5. Verify inventory notifications are processed from message broker
6. Verify database persistence: items added to cart should persist across requests

## Notes

- **Keycloak Integration**: The plan includes a placeholder for Keycloak/OIDC configuration in `application.properties` but does not detail realm and client setup. This should be coordinated with Keycloak v20.0.5 as described in the README.
- **Message Broker Choice**: Step 7 provides two options (Kafka or Artemis). The original code targets a WebLogic Topic; Kafka is recommended for modern cloud-native deployments, but Artemis can be used for a more direct JMS-to-messaging bridge.
- **Session Scope**: Quarkus native mode does not support `@SessionScoped`. The plan migrates to `@RequestScoped` where possible. If session state is truly needed, consider using external state stores (Redis) or converting to stateless design.
- **WebLogic JNDI**: All references to WebLogic JNDI (`weblogic.jndi.WLInitialContextFactory`, `t3://localhost:7001`) are removed. If other WebLogic resources are used elsewhere (not in this codebase), they will also need conversion.
- **Audit Logging Library**: The pom.xml currently pulls a system-scoped JAR (`audit-logging-library-1.0.0.jar`). This should be published to Maven Central or a private repository and added as a normal Maven dependency. The plan assumes this will be handled separately.
- **Build Output**: Quarkus builds to `target/quarkus-app/` (fast-jar mode) by default. CI/CD pipelines should be updated to reflect this change from traditional WAR output.
