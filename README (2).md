
URL: https://github.com/atikur163/Software-Engineering-and-Project-Managment/blob/main/README%20(2).md


Spring Boot


1. Application Class

Problems

The DemoApplication class has no @SpringBootApplication annotation.

Import for SpringApplication (org.springframework.boot.SpringApplication) is not included.

The SpringApplication.run() method has no args parameter. It should be SpringApplication.run(DemoApplication.class, args).

Cause

If there is no @SpringBootApplication annotation then Spring Boot will not automatically configure or component scan. Thus no Spring application context or embedded server will be generated. If there is no args parameter Spring will also not receive command line arguments for its environment configuration.

Remedy


```java

package com.example.demo;

import org.springframework.boot.SpringApplication;

import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication

public class DemoApplication {

public static void main(String[] args) {

SpringApplication.run(DemoApplication.class, args);

}}

```

2. Stereotype Annotation

Problems

OrderService should be annotated with @Service not @Repository.

OrderRepository is not annotated with a stereotype annotation. Consequently Spring will not identify it as a bean and hence will not inject it. This will result in a NoSuchBeanDefinitionException.

Incorrect spacing in the variable and type declaration; Order Repository order Repository;.

Remedy

```java

@Service

public class OrderService {

@Autowired

private OrderRepository orderRepository;
public List findAll() {

return orderRepository.findAll();

}}

@Repository

public class OrderRepository {

public List findAll() {

return new ArrayList<>();

}}

```
3. Dependency Injection

Problem

A NullPointerException is returned. A class is instantiated prior to Spring injecting dependencies. Therefore, at the time PaymentService()'s constructor is executed, gateway will still be null.

Option 1 – Constructor Injection (recommended)

```java

@Service

public class PaymentService {

private final PaymentGateway gateway;

public PaymentService(PaymentGateway gateway) {


this.gateway = gateway;

this.gateway.init();

}

}

```

Option 2 – Lifecycle Callback

```java

@Service

public class PaymentService {

@Autowired

private PaymentGateway gateway;

@PostConstruct


public void initGateway() {

gateway.init();

}

}

```
4. Dependency Injection – Ambiguity

Problem

Spring generates a NoUniqueBeanDefinitionException which is nested within an UnsatisfiedDependencyException. As both EmailNotifier and SmsNotifier implement the Notifier interface and are also defined as @Component beans, Spring is unable to decide which bean to inject based on type.

Option 1 – Include @Qualifier

```java

@Service

public class AlertService {

private final Notifier notifier;

public AlertService(@Qualifier("emailNotifier") Notifier notifier) {

this.notifier = notifier;

}
}

```

Option 2 – Apply @Primary annotation to the favoured implementation

```java

@Component

@Primary

public class EmailNotifier implements Notifier {

public void send(String msg) { /* email */ }

}

```
5. IoC – Bean

Problem

Using new AppConfig().dataSource() explicitly uses the new keyword to instantiate the class and so avoids Spring’s IoC system. Consequently, because Spring does not generate a CGLIB proxy for @Configuration beans, a new HikariDataSource connection pool is created for each invocation. This leads to resource leakage as the singleton bean is not shared.

Remedy

Inject the DataSource bean directly into ReportService:

```java

@Service

public class ReportService {

private final DataSource dataSource;

public ReportService(DataSource dataSource) {

this.dataSource = dataSource;

}
public void run() {

// use this.dataSource

}
}

```

6. JPA – Entities

Problems

All JPA @Entity classes require a field with @Id annotation (typically alongside @GeneratedValue), to specify the primary key.

There is no semicolon following private String email.

Entities do not contain getters and setters. These are required by JPA providers and frameworks to get and set values for private entity fields (unless field access is being used).

Remedy

```java

@Entity

public class Student {

@Id

@GeneratedValue(strategy = GenerationType.IDENTITY)

private Long id;

private String name;

@Column(name = "email")

private String email;

public Student() {}

// Getters and setters

public Long getId() { return id; }

public void setId(Long id) { this.id = id; }

public String getName() { return name; }

public void setName(String name) { this.name = name; }

public String getEmail() { return email; }

public void setEmail(String email) { this.email = email; }

}

```
7. JPA – Repository

Problems

Only interfaces may be used for Spring Data JPA repositories – classes are not permitted.

The JpaRepository needs to know both the entity and ID types. Simply using it without specifying these is inadequate.

As findByNameAndAge() refers to two entity fields, it must take two parameters (String name and int age).

Note: Although it is not strictly necessary to apply the @Repository annotation to a JpaRepository interface, it can be safely done.

Rewrite

```java

public interface StudentRepository extends JpaRepository {

List findByNameAndAge(String name, int age);

}

```

8. JDBC

Problems

SQL injection is possible as user provided information (for example city) is concatenated directly into the SQL string. Malicious SQL can therefore be inserted.

Resources are not closed. Connection, Statement and ResultSet objects are never closed. Therefore, irrespective of whether an exception is raised or not, database connections are not freed up and ultimately the connection pool is depleted.

Rewrite (JdbcTemplate)

```java

public List getNames(String city) {

String sql = "SELECT name FROM users WHERE city = ?";

return jdbcTemplate.queryForList(sql, String.class, city);

}

```

9. REST API – Controller

Problems and Consequences

@Controller rather than @RestController – The @RestController annotation contains the @ResponseBody annotation. If this is omitted then Spring will attempt to interpret returned User objects as view templates. Consequently, either a 404 error or error relating to view resolution will occur, rather than the anticipated JSON response.

Absence of @PathVariable – In getUser(Long id), Spring does not associate the {id} URL variable with the method parameter. Thus the id parameter remains null.

Lack of @RequestBody – Within create(User user), Spring anticipates that parameters will be provided in either a form or query string format. It does not convert the JSON request body into a User object and so this will contain all null attribute values.

Remedy

```java

@RestController

@RequestMapping("/api/users")

public class UserController {

@Autowired

private UserService userService;

@GetMapping("/{id}")

public User getUser(@PathVariable Long id) {

return userService.findById(id);

}

@PostMapping

public User create(@RequestBody User user) {

return userService.save(user);

}
}

```

10. REST API – HTTP and Error Management

Problems

Improper use of Optional.get() – Invoking .get() without verifying that a value exists can cause an unhandled NoSuchElementException to be raised. This results in a 500 Internal Server Error being returned if a product does not exist, whereas 404 Not Found should be returned.

Incorrect HTTP verb and URL – An RPC-style method is employed for deletion, with @PostMapping("/delete/{id}"). However, in accordance with good RESTful practice, deletions should be effected via @DeleteMapping("/{id}").

Wrong HTTP status code – Post-deletion, a 200 OK status is returned along with a plain text ‘deleted’ message. Rather than this, 204 No Content should be sent.

Rewrite

```java

@RestController

@RequestMapping("/api/products")

public class ProductController {

private final ProductRepository repo;

public ProductController(ProductRepository repo) {

this.repo = repo;

}

@GetMapping("/{id}")

public ResponseEntity get(@PathVariable Long id) {

return repo.findById(id)

.map(ResponseEntity::ok)

.orElse(ResponseEntity.notFound().build());

}
@DeleteMapping("/{id}")

public ResponseEntity delete(@PathVariable Long id) {

if (!repo.existsById(id)) {

return ResponseEntity.notFound().build();

}
repo.deleteById(id);
return ResponseEntity.noContent().build();

}}

```
