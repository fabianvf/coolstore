# Migration Plan

## Goal
Migrate a Java EE 7 monolithic web application from JBoss EAP 7.4 to Quarkus, modernizing the persistence layer and core business logic while maintaining functional equivalence.

## Source → Target
Java EE 7 / JBoss EAP 7.4 → Quarkus 3.x (Jakarta EE)

## Scope
- Files affected: 30 (pom.xml, 24 Java source files, persistence.xml, and configuration files)
- Estimated complexity: Medium
- Hardest areas:
  1. Message-Driven Bean conversion (MDB → Quarkus JMS/Reactive Messaging)
  2. Persistence layer migration (javax.persistence → jakarta.persistence)
  3. CDI context and lifecycle management (@Stateless/@SessionScoped → @ApplicationScoped/@RequestScoped)
  4. WebLogic-specific artifacts (InventoryNotificationMDB)

## Key Decisions Applied
1. **JMS Implementation**: Using Quarkus SmallRye Reactive Messaging instead of EJB MessageDriven Beans for better cloud-native support and testability
2. **Persistence**: Using Quarkus JPA with Hibernate ORM (jakarta.persistence) for compatibility
3. **EntityManager Injection**: Switching from @PersistenceContext to @Inject with Quarkus managed EntityManager
4. **Context Scopes**: 
   - @Stateless EJBs → @ApplicationScoped services
   - @SessionScoped endpoints → @RequestScoped endpoints
5. **Datasource Configuration**: Moving from JNDI lookups in persistence.xml to Quarkus application.properties
6. **Logging**: Keeping java.util.logging with Quarkus integration (no JBoss logging APIs)
7. **WebLogic Removal**: Deleting WebLogic-specific classes (StartupListener, ApplicationLifecycleListener stubs); using Quarkus lifecycle events instead
8. **Flyway Migrations**: Retained as-is; Quarkus has native Flyway support

## Approach

### Phase 1: Build Configuration
Update Maven POM to replace Java EE 7 dependencies with Quarkus BOM and required extensions (JPA, REST, JMS/Reactive Messaging, PostgreSQL driver).

### Phase 2: Persistence Layer
Convert JPA entity annotations from javax.persistence to jakarta.persistence. Update the persistence.xml to match Quarkus naming conventions and remove JNDI references. Add Quarkus-specific configuration for datasource in application.properties.

### Phase 3: Service Layer
Convert EJB Stateless beans to Quarkus @ApplicationScoped services. Update EntityManager injection from @PersistenceContext to @Inject. Remove EJB-specific lifecycle methods and replace with Quarkus @Observes (Startup/Shutdown) if needed. Add Panache ORM support where beneficial.

### Phase 4: Message Processing
Convert Message-Driven Beans (MDB) to Quarkus SmallRye Reactive Messaging consumers. Update JMS connection logic to use Quarkus managed messaging. Adapt TopicConnection manual initialization to declarative Quarkus channel configuration.

### Phase 5: REST Layer
Convert REST endpoints from javax.ws.rs to jakarta.ws.rs. Update context scoping from @SessionScoped to @RequestScoped (Quarkus REST endpoints are inherently per-request). Convert JAX-RS application class configuration to Quarkus REST defaults.

### Phase 6: Utilities & Configuration
Update all utility classes to use jakarta.* namespaces. Remove WebLogic-specific startup listeners. Add Quarkus lifecycle observers where startup initialization is needed. Create application.properties for Quarkus configuration (database, logging, server port).

---

## Steps

### Step 1: Update pom.xml with Quarkus BOM
- Phase: Build Configuration
- File: pom.xml
- Action: MODIFY
- What to do:
    - Remove Java EE 7 dependencies: javax:javaee-web-api, javax:javaee-api, org.jboss.spec.javax.jms, org.jboss.spec.javax.rmi
    - Replace with Quarkus BOM in dependencyManagement:
      ```xml
      <dependencyManagement>
        <dependencies>
          <dependency>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-bom</artifactId>
            <version>3.4.3</version>
            <type>pom</type>
            <scope>import</scope>
          </dependency>
        </dependencies>
      </dependencyManagement>
      ```
    - Add Quarkus extensions:
      - quarkus-hibernate-orm (JPA)
      - quarkus-jdbc-postgresql (PostgreSQL driver)
      - quarkus-jms (ActiveMQ/JMS)
      - quarkus-smallrye-reactive-messaging (for MDB replacement)
      - quarkus-rest (REST endpoints)
      - quarkus-flyway (database migrations)
    - Replace maven-compiler-plugin with maven-shade-plugin and add quarkus-maven-plugin
    - Update packaging from war to jar
    - Ensure audit-logging-library JAR is still referenced (keep as system scope or relocate to lib/)
- Why: Quarkus requires its BOM for consistent dependency management and extensions architecture
- Depends on: none
- Verify: pom.xml parses without errors; no Java EE artifacts; all Quarkus extensions declared

### Step 2: Create Quarkus application.properties
- Phase: Build Configuration
- File: src/main/resources/application.properties
- Action: CREATE
- What to do: Create configuration file with:
    ```properties
    quarkus.application.name=coolstore-monolith
    quarkus.application.version=1.0.0-SNAPSHOT
    
    # Database Configuration
    quarkus.datasource.db-kind=postgresql
    quarkus.datasource.username=postgresUser
    quarkus.datasource.password=postgresPW
    quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/postgresDB
    
    # JPA/Hibernate Configuration
    quarkus.hibernate-orm.database.generation=none
    quarkus.hibernate-orm.log.sql=false
    quarkus.hibernate-orm.jdbc.statement-fetch-size=20
    quarkus.hibernate-orm.jdbc.batch-size=10
    
    # Flyway
    quarkus.flyway.migrate-at-start=true
    
    # REST
    quarkus.rest.path=/services
    
    # JMS/Messaging (for ActiveMQ/MDB conversion)
    quarkus.jms.queue.orders=topic/orders
    
    # Logging
    quarkus.log.level=INFO
    quarkus.log.category."com.redhat.coolstore".level=DEBUG
    ```
- Why: Quarkus uses application.properties for all configuration; replaces JNDI lookups and JBoss datasource definitions
- Depends on: Step 1
- Verify: File exists; contains all required properties for PostgreSQL, JPA, and Flyway

### Step 3: Migrate Order entity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/Order.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
    - Replace all `import javax.inject.*` with `import jakarta.inject.*`
    - No other code changes required (JPA annotations remain structurally identical)
- Why: Jakarta EE replaces the javax namespace; entity structure is compatible
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 4: Migrate OrderItem entity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/OrderItem.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
    - No other code changes required
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 5: Migrate CatalogItemEntity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/CatalogItemEntity.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 6: Migrate InventoryEntity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/InventoryEntity.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 7: Migrate Product entity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/Product.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 8: Migrate Promotion entity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/Promotion.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 9: Migrate ShoppingCart entity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/ShoppingCart.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
    - Replace all `import javax.inject.*` with `import jakarta.inject.*`
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 10: Migrate ShoppingCartItem entity to jakarta.persistence
- Phase: Persistence Layer
- File: src/main/java/com/redhat/coolstore/model/ShoppingCartItem.java
- Action: MODIFY
- What to do:
    - Replace all `import javax.persistence.*` with `import jakarta.persistence.*`
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; no javax.persistence imports remain

### Step 11: Update persistence.xml for Quarkus
- Phase: Persistence Layer
- File: src/main/resources/META-INF/persistence.xml
- Action: MODIFY
- What to do:
    - Remove the `<jta-data-source>java:jboss/datasources/CoolstoreDS</jta-data-source>` line (Quarkus manages datasources via application.properties)
    - Simplify to:
      ```xml
      <?xml version="1.0" encoding="UTF-8"?>
      <persistence version="2.1"
                   xmlns="http://xmlns.jcp.org/xml/ns/persistence" 
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd">
          <persistence-unit name="primary" transaction-type="JTA">
              <properties>
                  <property name="jakarta.persistence.schema-generation.database.action" value="none"/>
                  <property name="hibernate.show_sql" value="false" />
                  <property name="hibernate.format_sql" value="true" />
                  <property name="hibernate.use_sql_comments" value="true" />
              </properties>
          </persistence-unit>
      </persistence>
      ```
    - Change javax.persistence.* property names to jakarta.persistence.*
- Why: Quarkus configures datasources via application.properties; javax → jakarta namespace
- Depends on: Step 1, Step 2
- Verify: File is valid XML; Quarkus recognizes datasource from application.properties

### Step 12: COMPLEX — Convert Resources (EntityManager producer) for Quarkus
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/persistence/Resources.java
- Action: MODIFY
- What to do:
    - BEFORE: CDI produces EntityManager via @PersistenceContext
    - AFTER: Quarkus injects EntityManager directly; remove producer pattern
    - Specific changes:
      1. Delete the entire Resources class (not needed; Quarkus auto-injects EntityManager)
      2. In services, change from:
         ```java
         @Inject
         private EntityManager em;
         ```
         to same code (Quarkus recognizes this pattern automatically)
    - Alternative: Keep Resources but simplify to:
      ```java
      package com.redhat.coolstore.persistence;
      import jakarta.enterprise.context.Dependent;
      import jakarta.persistence.EntityManager;
      
      @Dependent
      public class Resources {
          // Quarkus auto-injects EntityManager; no @PersistenceContext needed
      }
      ```
- Why: Quarkus natively manages and injects EntityManager; the producer pattern is unnecessary overhead
- Depends on: Step 1, Step 2
- Verify: Services compile and can be instantiated; no PersistenceContext errors

### Step 13: Convert OrderService from @Stateless to @ApplicationScoped
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/service/OrderService.java
- Action: MODIFY
- What to do:
    - Replace `import javax.ejb.Stateless;` with `import jakarta.enterprise.context.ApplicationScoped;`
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Replace `import javax.inject.*` with `import jakarta.inject.*`
    - Replace `import javax.persistence.*` with `import jakarta.persistence.*`
    - Keep @Inject for EntityManager (Quarkus provides this)
    - Keep @PostConstruct and @PreDestroy as-is (jakarta.annotation.PostConstruct/PreDestroy)
    - Replace `import javax.annotation.*` with `import jakarta.annotation.*`
- Why: Quarkus uses CDI for dependency management; @ApplicationScoped replaces @Stateless for singleton-like services
- Depends on: Step 1, Step 12
- Verify: Service compiles; methods are accessible

### Step 14: Convert CatalogService from @Stateless to @ApplicationScoped
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/service/CatalogService.java
- Action: MODIFY
- What to do:
    - Replace `import javax.ejb.Stateless;` with `import jakarta.enterprise.context.ApplicationScoped;`
    - Replace `@Stateless` annotation with `@ApplicationScoped`
    - Replace all `javax.` imports with `jakarta.` equivalents
    - Keep @Inject for EntityManager and Logger
- Why: Quarkus CDI replaces EJB annotations
- Depends on: Step 1
- Verify: Service compiles; CatalogService can be injected into endpoints

### Step 15: Convert ShoppingCartService from @Stateless to @ApplicationScoped
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/service/ShoppingCartService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` with `@ApplicationScoped`
    - Replace all `javax.` imports with `jakarta.`
- Why: Quarkus CDI replaces EJB annotations
- Depends on: Step 1
- Verify: Service compiles; can be injected into endpoints

### Step 16: Convert ProductService from @Stateless to @ApplicationScoped
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/service/ProductService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` with `@ApplicationScoped`
    - Replace all `javax.` imports with `jakarta.`
- Why: Quarkus CDI replaces EJB annotations
- Depends on: Step 1
- Verify: Service compiles; can be injected into endpoints

### Step 17: Convert PromoService from @Stateless to @ApplicationScoped
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/service/PromoService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` with `@ApplicationScoped`
    - Replace all `javax.` imports with `jakarta.`
- Why: Quarkus CDI replaces EJB annotations
- Depends on: Step 1
- Verify: Service compiles; can be injected into endpoints

### Step 18: Convert ShippingService from @Stateless to @ApplicationScoped
- Phase: Service Layer
- File: src/main/java/com/redhat/coolstore/service/ShippingService.java
- Action: MODIFY
- What to do:
    - Replace `@Stateless` with `@ApplicationScoped`
    - Replace all `javax.` imports with `jakarta.`
- Why: Quarkus CDI replaces EJB annotations
- Depends on: Step 1
- Verify: Service compiles; can be injected into endpoints

### Step 19: COMPLEX — Convert OrderServiceMDB to Quarkus Reactive Messaging Consumer
- Phase: Message Processing
- File: src/main/java/com/redhat/coolstore/service/OrderServiceMDB.java
- Action: MODIFY
- What to do:
    - BEFORE: EJB MessageDriven Bean with @MessageDriven and ActivationConfigProperty for JNDI topic lookup
    - AFTER: Quarkus SmallRye Reactive Messaging consumer
    - Specific changes:
      1. Remove: `import javax.ejb.*`, `import javax.jms.*` (keep TextMessage if needed temporarily)
      2. Add: `import org.eclipse.microprofile.reactive.messaging.Incoming;`
      3. Remove entire @MessageDriven annotation and ActivationConfigProperty array
      4. Remove: `implements MessageListener`
      5. Rename `onMessage(Message rcvMessage)` to `onOrderMessage(String orderStr)` and change signature to:
         ```java
         @Incoming("orders")
         public void onOrderMessage(String orderStr) {
             System.out.println("\nMessage recd !");
             try {
                 System.out.println("Received order: " + orderStr);
                 Order order = Transformers.jsonToOrder(orderStr);
                 System.out.println("Order object is " + order);
                 orderService.save(order);
                 order.getItemList().forEach(orderItem -> {
                     catalogService.updateInventoryItems(orderItem.getProductId(), orderItem.getQuantity());
                 });
             } catch (Exception e) {
                 throw new RuntimeException(e);
             }
         }
         ```
      6. Remove TextMessage casting and JMSException handling; replace with general Exception
      7. Add to application.properties: `mp.messaging.incoming.orders.connector=smallrye-jms` and JMS broker URL
      8. Add jakarta annotations: `import jakarta.inject.Inject;`
- Why: Quarkus SmallRye Reactive Messaging provides cloud-native, non-blocking message handling; MDB pattern is EJB-specific
- Depends on: Step 1, Step 2, Step 13, Step 14
- Verify: Class compiles; @Incoming annotation recognized; consumed messages flow correctly

### Step 20: COMPLEX — Convert InventoryNotificationMDB to Quarkus Reactive Messaging
- Phase: Message Processing
- File: src/main/java/com/redhat/coolstore/service/InventoryNotificationMDB.java
- Action: MODIFY
- What to do:
    - BEFORE: Implements MessageListener with manual JNDI/TopicConnection setup for WebLogic
    - AFTER: Quarkus SmallRye Reactive Messaging consumer
    - Specific changes:
      1. Remove all WebLogic JNDI code (JNDI_FACTORY, JMS_FACTORY, getInitialContext, manual TopicConnection setup)
      2. Remove: `implements MessageListener`, init(), close() methods
      3. Replace entire class with:
         ```java
         package com.redhat.coolstore.service;
         
         import jakarta.inject.Inject;
         import org.eclipse.microprofile.reactive.messaging.Incoming;
         import com.redhat.coolstore.model.Order;
         import com.redhat.coolstore.utils.Transformers;
         import java.util.logging.Logger;
         
         public class InventoryNotificationMDB {
             
             private static final int LOW_THRESHOLD = 50;
             
             @Inject
             private CatalogService catalogService;
             
             @Inject
             Logger log;
             
             @Incoming("orders")
             public void onOrderMessage(String orderStr) {
                 try {
                     System.out.println("received message inventory");
                     Order order = Transformers.jsonToOrder(orderStr);
                     order.getItemList().forEach(orderItem -> {
                         int old_quantity = catalogService.getCatalogItemById(orderItem.getProductId()).getInventory().getQuantity();
                         int new_quantity = old_quantity - orderItem.getQuantity();
                         if (new_quantity < LOW_THRESHOLD) {
                             System.out.println("Inventory for item " + orderItem.getProductId() + " is below threshold (" + LOW_THRESHOLD + "), contact supplier!");
                         } else {
                             orderItem.setQuantity(new_quantity);
                         }
                     });
                 } catch (Exception e) {
                     log.severe("An exception occurred: " + e.getMessage());
                 }
             }
         }
         ```
      5. Add jakarta imports: `import jakarta.inject.Inject;`
- Why: WebLogic JNDI is not available in Quarkus; Reactive Messaging provides standard, portable message handling
- Depends on: Step 1, Step 2, Step 14
- Verify: Class compiles; can be instantiated; @Incoming("orders") binds to messaging channel

### Step 21: Convert RestApplication to Quarkus defaults
- Phase: REST Layer
- File: src/main/java/com/redhat/coolstore/rest/RestApplication.java
- Action: MODIFY
- What to do:
    - Optionally delete this file entirely (Quarkus defaults to /services path based on application.properties)
    - If keeping, replace `import javax.ws.rs.*` with `import jakarta.ws.rs.*`
- Why: Quarkus configures REST base path via application.properties (quarkus.rest.path=/services)
- Depends on: Step 1, Step 2
- Verify: File deleted or updated; REST endpoints accessible at /services

### Step 22: Convert CartEndpoint from @SessionScoped to @RequestScoped
- Phase: REST Layer
- File: src/main/java/com/redhat/coolstore/rest/CartEndpoint.java
- Action: MODIFY
- What to do:
    - Replace `import javax.enterprise.context.SessionScoped;` with `import jakarta.enterprise.context.RequestScoped;`
    - Replace `@SessionScoped` annotation with `@RequestScoped`
    - Replace all `javax.ws.rs.*` imports with `jakarta.ws.rs.*`
    - Replace all `javax.inject.*` imports with `jakarta.inject.*`
    - Keep @Path, @GET, @POST, @DELETE, @PathParam, @Produces annotations (names unchanged)
    - Remove serialVersionUID if present (RequestScoped services don't need it)
- Why: Quarkus REST endpoints are inherently per-request; @SessionScoped requires explicit session management, not typical for REST APIs
- Depends on: Step 1, Step 15
- Verify: Endpoint compiles; REST methods are callable

### Step 23: Convert ProductEndpoint from @SessionScoped to @RequestScoped
- Phase: REST Layer
- File: src/main/java/com/redhat/coolstore/rest/ProductEndpoint.java
- Action: MODIFY
- What to do:
    - Replace `@SessionScoped` with `@RequestScoped`
    - Replace all `javax.*` imports with `jakarta.*`
- Why: Per-request scope matches REST stateless architecture
- Depends on: Step 1, Step 16
- Verify: Endpoint compiles; can be injected and called

### Step 24: Convert OrderEndpoint from @SessionScoped to @RequestScoped
- Phase: REST Layer
- File: src/main/java/com/redhat/coolstore/rest/OrderEndpoint.java
- Action: MODIFY
- What to do:
    - Replace `@SessionScoped` with `@RequestScoped`
    - Replace all `javax.*` imports with `jakarta.*`
- Why: Per-request scope matches REST stateless architecture
- Depends on: Step 1, Step 13
- Verify: Endpoint compiles; can be injected and called

### Step 25: Update Producers utility for Quarkus
- Phase: Utilities & Configuration
- File: src/main/java/com/redhat/coolstore/utils/Producers.java
- Action: MODIFY
- What to do:
    - Replace `import javax.enterprise.inject.*` with `import jakarta.enterprise.inject.*`
    - Replace `import javax.enterprise.inject.spi.*` with `import jakarta.enterprise.inject.spi.*`
    - Keep @Produces annotation and Logger production method as-is (names unchanged)
- Why: Jakarta EE namespace migration
- Depends on: Step 1
- Verify: File compiles; Logger producer available to all services

### Step 26: Update DataBaseMigrationStartup for Quarkus lifecycle
- Phase: Utilities & Configuration
- File: src/main/java/com/redhat/coolstore/utils/DataBaseMigrationStartup.java
- Action: MODIFY
- What to do:
    - If this class has @Singleton or @Stateless EJB annotations, replace with `@ApplicationScoped`
    - Replace all `javax.*` imports with `jakarta.*`
    - If it uses ServletContextListener, replace with Quarkus @Observes(Startup.class) event handler
    - Change to:
      ```java
      @ApplicationScoped
      public class DataBaseMigrationStartup {
          @Observes(Startup.class)
          public void onStart() {
              // Existing migration logic
          }
      }
      ```
- Why: Quarkus uses CDI lifecycle events instead of servlet listeners
- Depends on: Step 1, Step 2
- Verify: File compiles; Flyway migrations run at startup

### Step 27: Update Transformers utility for Quarkus
- Phase: Utilities & Configuration
- File: src/main/java/com/redhat/coolstore/utils/Transformers.java
- Action: MODIFY
- What to do:
    - Replace any `javax.*` imports with `jakarta.*` if present
    - Likely no changes needed if it's a pure utility (check file for javax imports)
- Why: Consistency in jakarta namespace
- Depends on: none
- Verify: File compiles; JSON transformations work

### Step 28: DELETE WebLogic-specific StartupListener
- Phase: Utilities & Configuration
- File: src/main/java/com/redhat/coolstore/utils/StartupListener.java
- Action: DELETE
- What to do: Delete this file entirely
- Why: StartupListener extends WebLogic ApplicationLifecycleListener, which is not available in Quarkus; replace with @Observes(Startup.class) in a CDI bean if lifecycle hooks are needed
- Depends on: Step 26 (if lifecycle events are needed elsewhere)
- Verify: File removed from repository

### Step 29: DELETE WebLogic ApplicationLifecycleListener stubs
- Phase: Utilities & Configuration
- File: src/main/java/weblogic/application/ApplicationLifecycleListener.java
- Action: DELETE
- What to do: Delete this file and the entire weblogic/ package
- Why: WebLogic API stubs are not needed in Quarkus
- Depends on: Step 28
- Verify: weblogic/ package removed

### Step 30: DELETE WebLogic ApplicationLifecycleEvent stub
- Phase: Utilities & Configuration
- File: src/main/java/weblogic/application/ApplicationLifecycleEvent.java
- Action: DELETE
- What to do: Delete this file
- Why: WebLogic API stubs not needed; Quarkus uses CDI events
- Depends on: Step 28
- Verify: weblogic/ package fully removed

### Step 31: DELETE WebLogic logging stubs (optional)
- Phase: Utilities & Configuration
- File: src/main/java/weblogic/i18n/logging/NonCatalogLogger.java
- Action: DELETE
- What to do: Delete this file
- Why: WebLogic logging APIs not needed; use java.util.logging or SLF4J via Quarkus
- Depends on: Step 29
- Verify: File removed

---

## Verification

### Build
```bash
mvn clean compile
```

### Test
```bash
mvn test
```
(If tests exist; adjust command based on test framework)

### Run
```bash
mvn quarkus:dev
```
or after building:
```bash
java -jar target/monolith-1.0.0-SNAPSHOT-runner.jar
```

### Blackbox / Runtime Verification
1. Start PostgreSQL container (using provided script in README)
2. Start Keycloak container on port 8081 (using provided script in README)
3. Run Quarkus application (dev mode or packaged JAR)
4. Verify application starts without errors (check logs for no javax.* import errors)
5. Test key flows:
   - GET /services/product → Returns list of products from database
   - POST /services/cart/{cartId}/{itemId}/{quantity} → Adds item to shopping cart
   - POST /services/cart/checkout/{cartId} → Processes order and triggers message processing
   - Verify order saved to database and inventory updated via MDB (now Reactive Messaging consumer)

### Expected Outcomes
- Application starts and listens on configured port (default 8080 in Quarkus)
- Database migrations run successfully via Flyway
- REST endpoints respond to HTTP requests
- Order messages are consumed and processed correctly
- No ClassNotFoundException or IllegalAccessError for javax.* classes
- Logs show Quarkus boot process (no JBoss EAP bootstrap)

---

## Notes

### Gotchas and Special Cases

1. **EntityManager Injection**: Quarkus automatically provides EntityManager when using `@Inject`; the `@PersistenceContext` annotation is not needed and may cause issues. Use `@Inject EntityManager` exclusively.

2. **SessionScoped Endpoints**: HTTP sessions are stateless by default in cloud-native architectures. Changing @SessionScoped to @RequestScoped is correct for REST APIs. If session state is truly needed, use Quarkus distributed session support (optional Redis/Infinispan backend).

3. **Message Processing**: Reactive Messaging in Quarkus is non-blocking and efficient, but the actual JMS broker (ActiveMQ, RabbitMQ, etc.) must be running. Ensure the application.properties points to a live broker. For development, Quarkus can use in-memory messaging.

4. **Flyway Migrations**: The existing Flyway scripts in src/main/resources/db/migration/ will continue to work. Quarkus supports Flyway natively via the quarkus-flyway extension. Migrations run automatically at startup if `quarkus.flyway.migrate-at-start=true`.

5. **Audit Logging Library**: The custom audit-logging-library JAR (from lib/) is a system-scoped dependency. Verify it doesn't use javax.* classes internally. If it does, it must be rebuilt against Jakarta EE APIs or excluded.

6. **WebLogic Removal**: Several files in the weblogic/ package tree are stubs/APIs specific to WebLogic. These are deleted in steps 28-31. If the application never actually called into these (they were just class stubs), deletion is safe.

7. **Keycloak Integration**: The keycloak.json file in webapp/ is for the Keycloak JavaScript adapter (frontend). No changes needed there. Backend OAuth2 configuration is typically handled via application.properties or Quarkus Security extensions.

8. **REST Application Class**: The RestApplication class (extends javax.ws.rs.core.Application) is optional in Quarkus. The quarkus-rest extension discovers endpoints automatically via @Path annotations. If the class is kept, only the imports need updating; if deleted, REST endpoints still work.

9. **Logging**: Quarkus integrates java.util.logging and SLF4J. The existing java.util.logging usage will continue to work. No code changes to logging calls are needed.

10. **Testing**: If unit or integration tests exist in src/test/, they will also need their imports updated from javax.* to jakarta.*. This plan assumes minimal test refactoring; the execute stage should handle test files similarly.

11. **Performance**: Quarkus native mode (ahead-of-time compilation) can significantly reduce memory footprint and startup time. After the migration compiles and runs in JVM mode, consider building a native image with `mvn package -Dnative`.

12. **ClassNotFoundException at Runtime**: If you see `java.lang.ClassNotFoundException: javax.persistence.*`, it means a JAR file or class bytecode still references the old namespace. Check the audit-logging-library JAR and any transitive dependencies; rebuild them against Jakarta EE if needed.
