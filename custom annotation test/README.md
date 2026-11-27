# CampusBoot

A tiny Spring-Boot-style framework built with **custom annotations** and **Java Reflection**, using only the standard library (Java 11+, no external dependencies).

It shows that `@Component`, `@Value`, `@GetMapping` and friends are not magic: they are annotations plus code that reads them at runtime.

## Features

| Annotation   | Applies to | Elements                                                        | What the engine does with it                          |
|--------------|-----------|-----------------------------------------------------------------|-------------------------------------------------------|
| `@Component` | Class     | `String value() default ""`                                     | `Container` creates and stores the class as a bean    |
| `@Value`     | Field     | `String value()` (config key)                                   | `Container` injects the config value into the field   |
| `@Range`     | Field     | `int min()`, `int max()`, `String message() default "Value out of range"` | `Validator` checks an `int` field is within bounds |
| `@Route`     | Method    | `String path()` (also accepts `value()`)                        | `Router` maps a URL path to the method                |

All four use `@Retention(RetentionPolicy.RUNTIME)` so reflection can see them while the program runs.

> **Note on `@Route`:** the spec names the element `path()`, but the starter code writes `@Route("/hello")`, which Java only allows for an element called `value()`. `@Route` therefore has both (`path()` and `value()`, each defaulting to `""`), and `@Route("/x")` and `@Route(path = "/x")` are equivalent.

## Project structure

```
CampusBoot/
├── Component.java        # annotation
├── Value.java            # annotation
├── Range.java            # annotation
├── Route.java            # annotation
├── Container.java        # mini IoC container + @Value injection
├── Validator.java        # @Range validation
├── Router.java           # @Route dispatching
├── GradeController.java  # sample @Component with @Value and @Route
├── ReportPrinter.java    # sample class with no annotation (gets skipped)
├── Student.java          # sample class with @Range fields
├── Main.java             # demo
└── answers.txt           # written reflection answers
```

## How it works

```
Main
 ├─ Container.scan()          reads @Component   -> creates beans
 ├─ Container.injectValues()  reads @Value       -> fills private fields
 ├─ Validator.validate()      reads @Range       -> reports violations
 └─ Router.dispatch()         reads @Route       -> invokes the method
```

- **Container**: for each class passed to `scan`, checks for `@Component`, instantiates it through the no-arg constructor, and registers it. The bean name is `value()`, or the simple class name with a lowercase first letter if empty. `injectValues` sets `@Value` fields using `setAccessible(true)` and converts to `String` or `int`.
- **Validator**: returns messages formatted as `fieldName - message (actual: value)`, or an empty list if everything is valid.
- **Router**: searches every bean for a matching `@Route` method, invokes it, and returns its `String` result, or `404 Not Found: <path>`.

## Build and run

Requires JDK 11 or newer.

```bash
javac -d out *.java
java -cp out Main
```

## Expected output

```
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: app.passMark -> GradeController.passMark
--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)
--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
```

## Mapping to Spring Boot

| CampusBoot   | Spring Boot                                   |
|--------------|-----------------------------------------------|
| `@Component` | `@Component` / `@Service` / `@Controller`     |
| `@Value`     | `@Value("${app.name}")`                       |
| `@Range`     | `@Min` / `@Max` (Bean Validation, with `@Valid`) |
| `@Route`     | `@GetMapping` / `@RequestMapping`             |

Real Spring also does dependency injection between beans, bean scopes, AOP proxies, an embedded web server, and classpath scanning, none of which CampusBoot implements.



MD : ATIKUR RAHMAN
ID : It24026
