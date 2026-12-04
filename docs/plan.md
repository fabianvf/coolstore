# Migration Plan

## Goal
Migrate the CoolStore Monolith application from Java EE 7 on JBoss EAP 7.4 to Quarkus 3 with Java 21, including upgrading the custom audit-logging-library from v1.x to v2.x.

## Source → Target
Java EE 7 (JBoss EAP 7.4, Java 8) → Quarkus 3 (Java 21)

## Scope
- Files affected: 28
- Estimated complexity: High
- Hardest areas:
  1. Message-Driven Beans (MDB) to Quarkus Messaging with Kafka
  2. Audit logging library v1.x to v2.x API refactoring with Java 21 records
  3. EJB lifecycle and transaction management to Quarkus CDI lifecycle

## Key Decisions Applied

1. **MDB Migration Strategy**: Converted OrderServiceMDB and InventoryNotificationMDB from JMS MessageListener to Quarkus Kafka messaging using `@Incoming` and `@Outgoing` annotations. This requires introducing Kafka as the message broker instead of JBoss JMS Topics.

2. **Audit Logging Refactoring**: Replaced `FileSystemAuditLogger` with `StreamableAuditLogger` configured for TCP, and replaced synchronous `logEvent()` calls with asynchronous `logEventAsync()`. The deprecated `AuditEvent.builder()` is replaced with direct record instantiation using Java 21 record syntax.

3. **EJB to CDI Conversion**: Converted `@Stateful` and `@Stateless` EJBs to Quarkus CDI beans with appropriate scopes (`@ApplicationScoped`, `@RequestScoped`, etc.). Removed EJB-specific features (transactions auto-managed in Quarkus via `@Transactional`).

4. **WebLogic Lifecycle Removal**: Removed WebLogic-specific `ApplicationLifecycleListener` and replaced with Quarkus lifecycle events using `@Observes` with `Startup` and `Shutdown` events.

5. **Configuration Source**: Persistence context configuration moved to `application.properties` instead of `persistence.xml`.

## Approach

**Phase 1: Build Configuration**
- Update pom.xml to Quarkus 3 BOM and Java 21
- Add Quarkus extensions for REST, JPA, Kafka, Logging
- Remove Java EE dependencies

**Phase 2: Models and Entities**
- Update JPA entities with modern annotations
- Migrate custom audit logging library usage

**Phase 3: Persistence and Resources**
- Migrate persistence.xml to application.properties
- Update Resources producer for EntityManager

**Phase 4: Services and Business Logic**
- Convert EJBs to CDI beans with proper scopes
- Replace custom audit logging v1.x with v2.x API
- Migrate Message-Driven Beans to Quarkus Messaging (Kafka)
- Update StartupListener to Quarkus lifecycle events

**Phase 5: REST Endpoints**
- Update JAX-RS annotations to Quarkus REST (RESTEasy)
- Ensure proper serialization with modern annotations

**Phase 6: Configuration Files**
- Create application.properties for Quarkus configuration
- Update beans.xml for Quarkus CDI
- Remove web.xml (no longer needed in Quarkus)

**Phase 7: Utilities**
- Migrate utility classes (Producers, Transformers, StartupListener)
- Remove WebLogic-specific code

**Phase 8: Cleanup**
- Remove legacy files (web.xml, WebLogic lifecycle classes)

## Steps

### Step 1: Update pom.xml to Quarkus 3
- Phase: Build Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Replace Java EE dependencies with Quarkus BOM
    - Update Java version from 1.8 to 21
    - Add Quarkus extensions: quarkus-resteasy-reactive, quarkus-hibernate-orm, quarkus-kafka-client, quarkus-jdbc-postgresql, quarkus-logging-json
    - Remove javaee-web-api and javaee-api dependencies
    - Update maven-compiler-plugin to Java 21
    - Update flyway-core to compatible version for Java 21
    - Ensure audit-logging-library v2.0.0 is specified
- Why: Quarkus uses a different set of dependencies and requires Java 21; legacy Java EE APIs are replaced with Quarkus equivalents
- Depends on: none
- Verify: pom.xml compiles without Java EE dependency conflicts; `mvn clean compile` succeeds

### Step 2: Update maven-compiler-plugin for Java 21
- Phase: Build Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Change source and target versions from 1.8 to 21 in maven-compiler-plugin
    - Add `<release>21</release>` configuration
- Why: Quarkus 3 and audit-logging-library v2.x require Java 21
- Depends on: Step 1
- Verify: `mvn clean compile` succeeds with Java 21 as source/target

### Step 3: Create application.properties for Quarkus
- Phase: Configuration Files
- File: src/main/resources/application.properties
- Action: CREATE
- What to do: Create file with:
    - Database configuration: `quarkus.datasource.jdbc.url`, `quarkus.datasource.username`, `quarkus.datasource.password`
    - Hibernate ORM: `quarkus.hibernate-orm.database.generation=update`
    - REST base path: `quarkus.rest.path=/services`
    - Logging: JSON format and level
    - Kafka configuration for messaging (bootstrap servers, security if needed)
    - TCP audit logger endpoint configuration
- Why: Quarkus centralized configuration replaces persistence.xml and WEB-INF/web.xml
- Depends on: Step 1
- Verify: File exists with required properties

### Step 4: Update persistence.xml for Quarkus Hibernate ORM
- Phase: Persistence and Resources
- File: src/main/resources/META-INF/persistence.xml
- Action: MODIFY
- What to do:
    - Remove javax.persistence schema declarations
    - Change to Quarkus Hibernate ORM format using `<persistence-unit name="default">` with `<provider>io.quarkus.hibernate.orm.runtime.HibernateOrmRecorder</provider>`
    - Simplify properties to only non-default overrides
    - Set `<property name="jakarta.persistence.schema-generation.database.action" value="update"/>`
- Why: Quarkus uses a simplified persistence configuration; migrate from javax to jakarta namespaces
- Depends on: Step 3
- Verify: `mvn clean compile` recognizes persistence configuration

### Step 5: Update beans.xml for Quarkus CDI
- Phase: Configuration Files
- File: src/main/webapp/WEB-INF/beans.xml
- Action: MODIFY
- What to do:
    - Update namespace from `http://xmlns.jcp.org/xml/ns/javaee` to Jakarta `jakarta.enterprise.beans`
    - Change `bean-discovery-mode="all"` to `bean-discovery-mode="annotated"` for performance
- Why: Quarkus uses Jakarta EE CDI namespace; annotated mode is preferred for Quarkus
- Depends on: Step 1
- Verify: CDI container initializes with Quarkus

### Step 6: Migrate Resources class (EntityManager producer)
- Phase: Persistence and Resources
- File: src/main/java/com/redhat/coolstore/persistence/Resources.java
- Action: MODIFY
- What to do:
    - Replace `@PersistenceContext` with `@Inject EntityManager`
    - Remove the producer method (Quarkus injects EntityManager directly)
    - Simplify to a dependency injection pattern
- Why: Quarkus uses direct CDI injection for EntityManager; @PersistenceContext is not needed
- Depends on: Step 4
- Verify: No compilation errors; EntityManager properly injected in services

### Step 7: COMPLEX — Migrate OrderService audit logging from v1.x to v2.x
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/OrderService.java
- Action: MODIFY
- What to do:
    - BEFORE: Uses `FileSystemAuditLogger` with synchronous `logEvent()` calls
    - AFTER: Uses `StreamableAuditLogger` configured for TCP with async `logEventAsync()` and Java 21 record instantiation
    - Specific changes:
        1. Remove imports: `com.enterprise.audit.logging.service.FileSystemAuditLogger`, `com.enterprise.audit.logging.config.AuditConfiguration`
        2. Add imports: `com.enterprise.audit.logging.service.StreamableAuditLogger`, `com.enterprise.audit.logging.model.AuditEvent`, `java.util.concurrent.CompletableFuture`
        3. Replace field: `FileSystemAuditLogger auditLogger` → `StreamableAuditLogger auditLogger`
        4. In @PostConstruct init():
            - Create TCP configuration: `AuditConfiguration config = new AuditConfiguration()` with `config.setTransportType("TCP")`, `config.setServerHost("localhost")`, `config.setServerPort(5000)`
            - Instantiate: `auditLogger = new StreamableAuditLogger(config)`
        5. Add logging calls using `logEventAsync()` with direct `AuditEvent` record instantiation (e.g., `new AuditEvent(action, userId, timestamp, status, metadata)`)
        6. Ensure @PreDestroy properly closes the logger
- Why: Audit logging library v2.x removed FileSystemAuditLogger, replaced with TCP-based streaming and async non-blocking API; Java 21 records replace builder pattern
- Depends on: Step 1, Step 2
- Verify: `mvn clean compile` succeeds; no FileSystemAuditLogger references remain

### Step 8: COMPLEX — Migrate OrderServiceMDB to Quarkus Messaging with Kafka
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/OrderServiceMDB.java
- Action: MODIFY
- What to do:
    - BEFORE: EJB Message-Driven Bean listening on JMS Topic via `@MessageDriven` and `MessageListener.onMessage()`
    - AFTER: Quarkus Kafka consumer using `@Incoming` annotation
    - Specific changes:
        1. Remove imports: `javax.ejb.ActivationConfigProperty`, `javax.ejb.MessageDriven`, `javax.jms.*`
        2. Add imports: `io.smallrye.reactive.messaging.annotations.Blocking`, `org.eclipse.microprofile.reactive.messaging.Incoming`, `com.fasterxml.jackson.databind.ObjectMapper`
        3. Remove class-level `@MessageDriven` annotation and `implements MessageListener`
        4. Remove `onMessage()` method
        5. Add new method: `@Incoming("orders-channel") @Blocking public void consumeOrder(String orderJson)` with same processing logic
        6. Replace `msg.getBody(String.class)` with direct parameter
        7. Keep `Transformers.jsonToOrder()` call and service injection logic
- Why: JMS Message-Driven Beans are not supported in Quarkus; Kafka is the modern message broker; `@Incoming` is Quarkus reactive messaging pattern
- Depends on: Step 1, Step 7
- Verify: `mvn clean compile` succeeds; Kafka channel properly configured in application.properties

### Step 9: Migrate InventoryNotificationMDB to Quarkus Messaging
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/InventoryNotificationMDB.java
- Action: MODIFY
- What to do:
    - Follow same pattern as Step 8
    - Convert from `@MessageDriven` listening on `topic/inventory` to `@Incoming("inventory-channel")`
    - Replace `MessageListener.onMessage()` with `@Incoming("inventory-channel") @Blocking public void consumeInventoryNotification(String message)`
- Why: Consistent with Quarkus Kafka messaging pattern
- Depends on: Step 8
- Verify: `mvn clean compile` succeeds; both Kafka channels configured

### Step 10: COMPLEX — Remove WebLogic lifecycle and migrate to Quarkus
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/utils/StartupListener.java
- Action: MODIFY
- What to do:
    - Remove inheritance from `weblogic.application.ApplicationLifecycleListener`
    - Remove WebLogic-specific overrides: `postStart()`, `preStop()`
    - Convert to Quarkus lifecycle by:
        1. Remove imports: `weblogic.application.*`
        2. Add imports: `io.quarkus.runtime.Startup`, `jakarta.enterprise.context.ApplicationScoped`, `jakarta.enterprise.event.Observes`, `io.quarkus.runtime.ShutdownEvent`, `io.quarkus.runtime.StartupEvent`
        3. Add `@ApplicationScoped` annotation to class
        4. Create method: `void onStart(@Observes StartupEvent ev) { log.info("AppListener(postStart)"); }`
        5. Create method: `void onStop(@Observes ShutdownEvent ev) { log.info("AppListener(preStop)"); }`
        6. Make class stateless (no longer extends ApplicationLifecycleListener)
- Why: WebLogic lifecycle listeners are not available in Quarkus; Quarkus provides lifecycle events via CDI @Observes pattern
- Depends on: Step 1
- Verify: `mvn clean compile` succeeds; Quarkus lifecycle events trigger on startup/shutdown

### Step 11: Update ShoppingCartService from @Stateful to @ApplicationScoped
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/ShoppingCartService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateful` annotation with `@ApplicationScoped`
    - Ensure no Stateful-specific behavior (passivation, remote access)
    - Verify all injections use `@Inject` (already present)
    - Add `@Transactional` to methods that modify database state if needed
- Why: Quarkus does not support EJB @Stateful; @ApplicationScoped is Quarkus equivalent for session-scoped beans
- Depends on: Step 1
- Verify: Bean properly scoped; no @Stateful references remain

### Step 12: Update CatalogService from @Stateless to @ApplicationScoped
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/CatalogService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Add `@Transactional` to methods that perform persistence operations (getCatalogItems, getCatalogItemById, updateInventoryItems)
    - Ensure EntityManager injection remains as `@Inject private EntityManager em`
- Why: Quarkus does not support EJB @Stateless; @ApplicationScoped with @Transactional is Quarkus equivalent; transactions are auto-managed
- Depends on: Step 6
- Verify: `mvn clean compile` succeeds; no @Stateless references remain

### Step 13: Update OrderService from @Stateless to @ApplicationScoped
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/OrderService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Add `@Transactional` to `save()`, `getOrders()`, `getOrderById()` methods
    - Ensure audit logging initialization remains in @PostConstruct
- Why: Quarkus does not support EJB @Stateless; @ApplicationScoped is Quarkus equivalent
- Depends on: Step 7
- Verify: Bean properly scoped; transactions auto-managed

### Step 14: Update ProductService from @Stateless to @ApplicationScoped
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/ProductService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Ensure no changes to business logic (service is stateless in nature)
- Why: EJB @Stateless not supported in Quarkus
- Depends on: Step 1
- Verify: Bean properly scoped

### Step 15: Update PromoService from @ApplicationScoped to explicit @ApplicationScoped (verify)
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/PromoService.java
- Action: MODIFY
- What to do:
    - Verify `@ApplicationScoped` annotation is present (it is in the source)
    - Ensure it implements `Serializable` (required for Quarkus CDI scoped beans)
    - No changes needed if already properly annotated
- Why: Verify existing annotation is Quarkus-compatible
- Depends on: Step 1
- Verify: Bean compiles without scope conflicts

### Step 16: Update ShoppingCartOrderProcessor from @Stateless to @ApplicationScoped
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/ShoppingCartOrderProcessor.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Add `@Transactional` if the bean modifies data
- Why: EJB @Stateless not supported; use Quarkus @ApplicationScoped
- Depends on: Step 1
- Verify: `mvn clean compile` succeeds

### Step 17: Update ShippingService from @Stateless to @ApplicationScoped
- Phase: Services and Business Logic
- File: src/main/java/com/redhat/coolstore/service/ShippingService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Ensure method signatures remain unchanged for compatibility
- Why: EJB @Stateless migration to Quarkus CDI
- Depends on: Step 1
- Verify: Bean properly scoped

### Step 18: Migrate CartEndpoint REST controller
- Phase: REST Endpoints
- File: src/main/java/com/redhat/coolstore/rest/CartEndpoint.java
- Action: MODIFY
- What to do:
    - Change `@SessionScoped` to `@RequestScoped` (Quarkus REST endpoints are typically request-scoped)
    - Ensure all JAX-RS annotations remain (@GET, @POST, @DELETE, @Path, @PathParam, @Produces)
    - Change imports from `javax.enterprise.context.SessionScoped` to `jakarta.enterprise.context.RequestScoped`
    - Ensure `implements Serializable` is kept (required for scoped beans)
- Why: Session scope is not ideal for REST endpoints; request scope is Quarkus standard; migrate from javax to jakarta namespaces
- Depends on: Step 11
- Verify: REST endpoint compiles and responds correctly

### Step 19: Migrate ProductEndpoint REST controller
- Phase: REST Endpoints
- File: src/main/java/com/redhat/coolstore/rest/ProductEndpoint.java
- Action: MODIFY
- What to do:
    - Follow same pattern as Step 18
    - Change `@SessionScoped` to `@RequestScoped`
    - Update namespace imports from javax to jakarta
- Why: Align with Quarkus REST best practices
- Depends on: Step 14
- Verify: REST endpoint compiles and responds

### Step 20: Migrate OrderEndpoint REST controller
- Phase: REST Endpoints
- File: src/main/java/com/redhat/coolstore/rest/OrderEndpoint.java
- Action: MODIFY
- What to do:
    - Follow same pattern as Steps 18-19
    - Change `@SessionScoped` to `@RequestScoped`
    - Update namespace imports from javax to jakarta
- Why: Align with Quarkus REST best practices
- Depends on: Step 13
- Verify: REST endpoint compiles and responds

### Step 21: Verify RestApplication base path
- Phase: REST Endpoints
- File: src/main/java/com/redhat/coolstore/rest/RestApplication.java
- Action: MODIFY
- What to do:
    - Ensure `@ApplicationPath("/services")` annotation is present
    - No other changes needed (extends Application is correct for Quarkus)
- Why: Verify base path is configured; no changes needed
- Depends on: Step 1
- Verify: Base path correctly configured

### Step 22: Update CatalogItemEntity JPA annotations
- Phase: Models and Entities
- File: src/main/java/com/redhat/coolstore/model/CatalogItemEntity.java
- Action: MODIFY
- What to do:
    - Change imports from `javax.persistence.*` to `jakarta.persistence.*`
    - Ensure `@Entity`, `@Table`, `@Id`, `@Column`, `@OneToOne`, `@PrimaryKeyJoinColumn`, `@CascadeType`, `@FetchType` all use jakarta imports
- Why: Quarkus uses Jakarta EE instead of javax
- Depends on: Step 1
- Verify: Entity compiles with jakarta imports

### Step 23: Update InventoryEntity JPA annotations
- Phase: Models and Entities
- File: src/main/java/com/redhat/coolstore/model/InventoryEntity.java
- Action: MODIFY
- What to do:
    - Change imports from `javax.persistence.*` to `jakarta.persistence.*`
    - Ensure all JPA annotations use jakarta namespace
- Why: Migrate from javax to jakarta namespaces
- Depends on: Step 1
- Verify: Entity compiles with jakarta imports

### Step 24: Update Order entity JPA annotations
- Phase: Models and Entities
- File: src/main/java/com/redhat/coolstore/model/Order.java
- Action: MODIFY
- What to do:
    - Change imports from `javax.persistence.*` to `jakarta.persistence.*`
    - Ensure `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@OneToMany`, `@JoinColumn` use jakarta imports
- Why: Migrate to jakarta EE namespaces
- Depends on: Step 1
- Verify: Entity compiles

### Step 25: Update OrderItem entity JPA annotations
- Phase: Models and Entities
- File: src/main/java/com/redhat/coolstore/model/OrderItem.java
- Action: MODIFY
- What to do:
    - Change all `javax.persistence.*` imports to `jakarta.persistence.*`
- Why: Migrate to jakarta EE
- Depends on: Step 1
- Verify: Entity compiles

### Step 26: Migrate Producers Logger producer
- Phase: Utilities
- File: src/main/java/com/redhat/coolstore/utils/Producers.java
- Action: MODIFY
- What to do:
    - Change imports from `javax.enterprise.inject.*` to `jakarta.enterprise.inject.*`
    - Ensure `@Produces` and `InjectionPoint` use jakarta namespace
- Why: Migrate to jakarta EE CDI
- Depends on: Step 1
- Verify: Producer compiles and injects Logger correctly

### Step 27: Update Transformers utility class
- Phase: Utilities
- File: src/main/java/com/redhat/coolstore/utils/Transformers.java
- Action: MODIFY
- What to do:
    - Ensure no Java EE imports remain
    - Verify all JSON transformation logic is compatible with Quarkus (no changes usually needed if using Jackson)
- Why: Utility class typically doesn't require changes; verify compatibility
- Depends on: Step 1
- Verify: Class compiles; transformations work in Quarkus context

### Step 28: Update DataBaseMigrationStartup utility
- Phase: Utilities
- File: src/main/java/com/redhat/coolstore/utils/DataBaseMigrationStartup.java
- Action: MODIFY
- What to do:
    - If this class has lifecycle hooks, update them to use Quarkus lifecycle events
    - Change any `javax.enterprise.*` imports to `jakarta.enterprise.*`
    - If it uses `@PostConstruct` or `@PreDestroy`, ensure they're from jakarta.annotation
- Why: Align with Quarkus CDI and Jakarta EE
- Depends on: Step 1
- Verify: Class compiles and runs at startup

### Step 29: Configure Kafka channels in application.properties
- Phase: Configuration Files
- File: src/main/resources/application.properties
- Action: MODIFY
- What to do: Add Kafka channel configurations:
    - `mp.messaging.incoming.orders-channel.connector=smallrye-kafka`
    - `mp.messaging.incoming.orders-channel.topic=orders`
    - `mp.messaging.incoming.inventory-channel.connector=smallrye-kafka`
    - `mp.messaging.incoming.inventory-channel.topic=inventory`
    - Kafka bootstrap server: `kafka.bootstrap.servers=localhost:9092`
- Why: Quarkus Messaging needs channel definitions for Kafka consumers
- Depends on: Step 3, Step 8, Step 9
- Verify: Kafka channels configured; consumer annotation bindings match

### Step 30: Delete WebLogic lifecycle stub files
- Phase: Cleanup
- File: src/main/java/weblogic/application/ApplicationLifecycleEvent.java
- Action: DELETE
- What to do: Delete file — no longer needed; Quarkus provides its own lifecycle events
- Why: WebLogic-specific stub classes are not needed in Quarkus
- Depends on: Step 10
- Verify: File no longer exists

### Step 31: Delete WebLogic application listener stub
- Phase: Cleanup
- File: src/main/java/weblogic/application/ApplicationLifecycleListener.java
- Action: DELETE
- What to do: Delete file — base class no longer used after Step 10 migration
- Why: WebLogic lifecycle pattern replaced with Quarkus CDI @Observes
- Depends on: Step 10
- Verify: File deleted; no references remain

### Step 32: Delete WebLogic NonCatalogLogger stub
- Phase: Cleanup
- File: src/main/java/weblogic/i18n/logging/NonCatalogLogger.java
- Action: DELETE
- What to do: Delete WebLogic-specific logging class
- Why: Quarkus provides standard Java logging via java.util.logging
- Depends on: Step 1
- Verify: File deleted

### Step 33: Delete web.xml deployment descriptor
- Phase: Cleanup
- File: src/main/webapp/WEB-INF/web.xml
- Action: DELETE
- What to do: Delete deployment descriptor — not needed by Quarkus
- Why: Quarkus auto-discovers and configures servlets/filters via annotations and classpath scanning
- Depends on: Step 1
- Verify: File deleted; Quarkus still boots correctly

## Verification

- **Build**: `mvn clean package` — builds to JAR (not WAR)
- **Test**: `mvn test` — runs unit tests if present (note: integration tests may need adjustment for Quarkus test framework)
- **Local Run**: `java -jar target/quarkus-app/quarkus-run.jar` — starts the Quarkus application
- **Blackbox**: 
  1. Start PostgreSQL container as per README
  2. Start Kafka broker (if not already running)
  3. Start Quarkus application
  4. Verify REST endpoints respond: `curl http://localhost:8080/services/cart/cart-123`
  5. Test product retrieval, cart checkout flow
  6. Verify audit logs are streamed to TCP endpoint
  7. Verify Kafka messages are consumed by OrderServiceMDB and InventoryNotificationMDB

## Notes

1. **Kafka Requirement**: Quarkus Messaging requires Kafka (or another compatible broker). The migration plan assumes Kafka will be used instead of JBoss JMS Topics. Update the application startup documentation to include Kafka bootstrap.

2. **Audit Logging TCP Endpoint**: The StreamableAuditLogger v2.x requires a TCP endpoint to stream audit logs. Configuration should specify host/port in application.properties. Ensure the endpoint is running (e.g., a syslog server or audit log collector) before starting the application.

3. **HTTP Port**: By default, Quarkus runs on port 8080 (not 8080-8085 like JBoss). Update client configurations accordingly.

4. **Performance Considerations**: 
   - Kafka message processing is asynchronous by default; ensure ordering is maintained if required
   - Async audit logging (logEventAsync) is non-blocking; ensure proper error handling in async context

5. **Testing Strategy**: 
   - Integration tests will need to use Quarkus test framework (@QuarkusTest)
   - Kafka integration tests may require Testcontainers for embedded Kafka
   - REST endpoint tests should use Quarkus REST client or HTTP client

6. **Database Migration**: Flyway is configured in pom.xml but runs before application startup in Quarkus. Ensure migration files in src/main/resources/db/migration/ are properly formatted.

7. **Serialization**: Ensure JSON serialization works correctly with new Java records in audit events; use `@JsonSerialize`/`@JsonDeserialize` if custom serialization is needed.

8. **Java 21 Language Features**: The migration enables use of Java 21 features (records, sealed classes, pattern matching). Consider refactoring model classes to use records if appropriate, but this is optional.

9. **Keycloak Integration**: The keycloak.json file in webapp/ suggests OAuth2/OIDC integration. Verify that Quarkus OIDC extension is properly configured via application.properties (quarkus.oidc.* properties).
