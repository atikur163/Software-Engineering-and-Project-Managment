# 🏗️ Creational Design Patterns (with Java Examples)

A beginner-friendly but detailed guide to **Creational Design Patterns** — what they are, why we use them, how they help in everyday software development, and a deep dive into each of the five patterns with real-life analogies and working **Java** code.

---

## 📑 Table of Contents

1. [What is a Creational Design Pattern?](#-what-is-a-creational-design-pattern)
2. [Why do we use them?](#-why-do-we-use-them)
3. [How do they help in daily life?](#-how-do-they-help-in-daily-life)
4. [The 5 Creational Patterns at a Glance](#-the-5-creational-patterns-at-a-glance)
5. [1. Singleton Pattern](#1-singleton-pattern)
6. [2. Abstract Factory Pattern](#2-abstract-factory-pattern)
7. [3. Factory Method Pattern](#3-factory-method-pattern)
8. [4. Prototype Pattern](#4-prototype-pattern)
9. [5. Builder Pattern](#5-builder-pattern)
10. [Comparison Table](#-comparison-table)
11. [How to Choose the Right Pattern](#-how-to-choose-the-right-pattern)
12. [Common Mistakes](#-common-mistakes)
13. [Repository Structure](#-suggested-repository-structure)
14. [References](#-references)
15. [Contributing](#-contributing)

---

## 🔹 What is a Creational Design Pattern?

A **design pattern** is a proven, reusable solution to a commonly occurring problem in software design. It is not finished code you copy-paste; it is a *template* for solving a problem that you adapt to your situation.

**Creational design patterns** are the group of patterns that deal with **object creation**. Instead of creating objects directly using `new` all over your code, these patterns give you flexible, controlled, and reusable ways to:

- decide **which** object to create,
- decide **how** to create it,
- decide **when** to create it, and
- hide the creation logic from the rest of the program.

> 💡 **In one sentence:** Creational patterns separate *how an object is made* from *how it is used*.

They were popularized by the book **"Design Patterns: Elements of Reusable Object-Oriented Software"** (1994) by the *Gang of Four (GoF)*: Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides.

---

## 🔹 Why do we use them?

Creating objects with a plain constructor looks simple, but in real projects it quickly causes problems:

| Problem without patterns | How creational patterns help |
|---|---|
| Code is **tightly coupled** to concrete classes (`new MySQLDatabase()` everywhere) | Code depends on **interfaces/abstractions**, not concrete classes |
| Changing a class means editing **dozens of places** | Creation logic lives in **one place** |
| Constructors with **10+ parameters** become unreadable | Objects are built **step by step** (Builder) |
| Creating expensive objects repeatedly **wastes memory/time** | Objects are **reused or cloned** (Singleton, Prototype) |
| Hard to **unit test** because objects can't be swapped | Easy to **inject mocks/fakes** |
| Hard to add new product types | New types are added **without touching existing code** (Open/Closed Principle) |

### ✅ Key benefits

- **Flexibility** – switch implementations without rewriting client code.
- **Reusability** – creation code is written once and reused.
- **Maintainability** – one place to change, fewer bugs.
- **Loose coupling** – classes know less about each other.
- **Testability** – dependencies can be replaced easily.
- **Performance** – avoid unnecessary or duplicate object creation.
- **Readability** – clear, expressive object construction.

### 🧱 Principles they support (SOLID)

- **S**ingle Responsibility – creation logic is separated from business logic.
- **O**pen/Closed – add new types without modifying existing code.
- **D**ependency Inversion – depend on abstractions, not concrete classes.

---

## 🔹 How do they help in daily life?

You use creational patterns *every day* — even if you don't notice — in the apps and frameworks around you, and you can also see them in the physical world.

### 🌍 Real-world analogies

| Pattern | Everyday analogy |
|---|---|
| **Singleton** | A country has only **one president/prime minister** at a time. Everyone refers to the same person. |
| **Factory Method** | You order "a ride" in a ride-hailing app. The app decides whether to send a **bike, car, or auto** based on your choice. You don't build the vehicle. |
| **Abstract Factory** | **IKEA furniture sets** — pick the "Modern" family and you get a matching chair, table, and sofa. Pick "Victorian" and everything matches that style. |
| **Prototype** | **Photocopying** a filled-out form or **copy-pasting a document** and tweaking it, instead of writing it from scratch. |
| **Builder** | Ordering a **custom burger or pizza**: choose the bun, patty, toppings, sauce step by step, then it is assembled. |

### 💻 Where you see them in real software (Java world)

| Pattern | Real examples |
|---|---|
| **Singleton** | `Runtime.getRuntime()`, Spring beans (default scope), logging service, app configuration, connection pool, cache manager |
| **Factory Method** | `Calendar.getInstance()`, `List.of(...)`, `NumberFormat.getInstance()`, `Integer.valueOf()`, payment gateways, notification senders (Email / SMS / Push) |
| **Abstract Factory** | `DocumentBuilderFactory`, `javax.xml.parsers`, JDBC `DriverManager` / `Connection` families, cross-platform UI toolkits (Swing look-and-feel), light/dark themes |
| **Prototype** | `Object.clone()` / `Cloneable`, copy constructors, cloning game characters/enemies, copying document templates |
| **Builder** | `StringBuilder`, `Stream.Builder`, `HttpRequest.newBuilder()`, `Locale.Builder`, Lombok's `@Builder`, Spring's `UriComponentsBuilder` |

### 🙋 How it helps *you* as a developer

- You spend **less time fixing bugs** caused by scattered `new` calls.
- Adding a new feature (e.g., a new payment method) means adding **one class**, not editing 20 files.
- Teammates instantly understand your code because patterns provide a **shared vocabulary** ("let's use a Factory here").
- Your app uses **less memory** and starts **faster**.
- Your code becomes **easier to test and scale**.

---

## 🔹 The 5 Creational Patterns at a Glance

| # | Pattern | One-line purpose |
|---|---|---|
| 1 | **Singleton** | Ensure a class has **only one instance** and provide a global access point to it. |
| 2 | **Abstract Factory** | Create **families of related objects** without specifying their concrete classes. |
| 3 | **Factory Method** | Let **subclasses decide** which class to instantiate. |
| 4 | **Prototype** | Create new objects by **cloning** an existing one. |
| 5 | **Builder** | Construct **complex objects step by step**. |

> 📝 **Note:** Some diagrams list "Abstract Pattern" — the official GoF name is **Abstract Factory**. Also, the GoF book calls the "Factory Pattern" the **Factory Method**. A *Simple Factory* (a single method with a `switch`) is a popular beginner variation but is technically not one of the 23 GoF patterns.

---

# 1. Singleton Pattern

## 📌 Intent
Ensure that a class has **exactly one instance** throughout the application and provide a **global point of access** to that instance.

## ❓ Problem
Some things should exist only once: a logger, a configuration manager, a database connection pool. If many instances are created, you risk:
- inconsistent state (two config objects with different values),
- wasted resources (multiple expensive connections),
- conflicting access to shared resources (two writers on one log file).

## 💡 Solution
1. Make the **constructor `private`** so outsiders can't call `new`.
2. Create a **`static` method** (e.g., `getInstance()`) that creates the instance the first time and returns the same one afterwards.
3. In multi-threaded programs, make creation **thread-safe**.

## 🧩 Structure

```
┌──────────────────────────────┐
│          Singleton           │
├──────────────────────────────┤
│ - static instance: Singleton │
├──────────────────────────────┤
│ - Singleton()                │
│ + static getInstance()       │
└──────────────────────────────┘
```

## ☕ Java example 1: Thread-safe (double-checked locking)

```java
import java.util.ArrayList;
import java.util.List;

public class Logger {

    // 'volatile' ensures changes are visible across threads
    private static volatile Logger instance;

    private final List<String> logs = new ArrayList<>();

    // private constructor -> no one can call 'new Logger()'
    private Logger() {
        System.out.println("Logger instance created");
    }

    public static Logger getInstance() {
        if (instance == null) {                    // 1st check (no locking, fast)
            synchronized (Logger.class) {
                if (instance == null) {            // 2nd check (with lock, safe)
                    instance = new Logger();
                }
            }
        }
        return instance;
    }

    public synchronized void log(String message) {
        logs.add(message);
        System.out.println("[LOG] " + message);
    }

    public synchronized List<String> getLogs() {
        return new ArrayList<>(logs);
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        Logger a = Logger.getInstance();
        Logger b = Logger.getInstance();

        a.log("App started");
        b.log("User logged in");

        System.out.println(a == b);          // true  -> same object
        System.out.println(a.getLogs());     // [App started, User logged in]
    }
}
```

## ☕ Java example 2: Bill Pugh (lazy + thread-safe, no `synchronized`)

```java
public class ConfigManager {

    private ConfigManager() {}

    // Inner class is loaded only when getInstance() is first called
    private static class Holder {
        private static final ConfigManager INSTANCE = new ConfigManager();
    }

    public static ConfigManager getInstance() {
        return Holder.INSTANCE;
    }
}
```

## ☕ Java example 3: Enum Singleton (recommended by *Effective Java*)

```java
public enum AppSettings {
    INSTANCE;

    private String theme = "light";

    public String getTheme() { return theme; }
    public void setTheme(String theme) { this.theme = theme; }
}

// Usage
// AppSettings.INSTANCE.setTheme("dark");
```

> ✅ The enum approach is automatically **thread-safe**, and safe against **reflection** and **serialization** attacks that can break the other versions.

## ✅ When to use
- Exactly one instance is needed (logger, config, cache, thread pool).
- You need stricter control over global state than global variables offer.

## ➕ Advantages
- Guarantees a single instance.
- Global access point.
- Lazy initialization (created only when first needed).
- Saves memory and resources.

## ➖ Disadvantages
- Acts like **global state**, which can hide dependencies.
- Harder to **unit test** (shared state between tests).
- Needs extra care in **multi-threaded** code.
- Can be broken by **reflection**, **serialization** and **cloning** (unless handled).
- Can violate the *Single Responsibility Principle*.

> ⚠️ **Tip:** Often called an *anti-pattern* when overused. Consider **dependency injection** (e.g., Spring) to pass a single shared object instead of using a hand-written Singleton.

---

# 2. Abstract Factory Pattern

## 📌 Intent
Provide an interface for creating **families of related or dependent objects** without specifying their concrete classes.

## ❓ Problem
Imagine a UI toolkit that must support **Light** and **Dark** themes (or Windows / macOS). Each theme needs a matching `Button`, `Checkbox`, `Window`, etc. If you create them separately, you might accidentally mix a *dark button* with a *light checkbox*.

## 💡 Solution
1. Declare **interfaces** for each product type (`Button`, `Checkbox`).
2. Declare an **Abstract Factory** interface with a creation method for each product.
3. Implement a **Concrete Factory** per family (`LightFactory`, `DarkFactory`) that creates products of that family only.
4. Client code works **only with the interfaces**, so it never knows which family it is using.

## 🧩 Structure

```
            ┌─────────────────────┐
            │  GUIFactory (iface) │
            │ + createButton()    │
            │ + createCheckbox()  │
            └─────────▲───────────┘
          ┌───────────┴───────────┐
┌─────────┴────────┐    ┌─────────┴────────┐
│   LightFactory   │    │   DarkFactory    │
└────────┬─────────┘    └────────┬─────────┘
         │ creates               │ creates
 LightButton, LightCheckbox   DarkButton, DarkCheckbox
```

## ☕ Java example

```java
// ---------- Abstract products ----------
interface Button {
    void render();
}

interface Checkbox {
    void render();
}

// ---------- Concrete products: Light family ----------
class LightButton implements Button {
    public void render() { System.out.println("Rendering a LIGHT button"); }
}

class LightCheckbox implements Checkbox {
    public void render() { System.out.println("Rendering a LIGHT checkbox"); }
}

// ---------- Concrete products: Dark family ----------
class DarkButton implements Button {
    public void render() { System.out.println("Rendering a DARK button"); }
}

class DarkCheckbox implements Checkbox {
    public void render() { System.out.println("Rendering a DARK checkbox"); }
}

// ---------- Abstract factory ----------
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// ---------- Concrete factories ----------
class LightFactory implements GUIFactory {
    public Button createButton()     { return new LightButton(); }
    public Checkbox createCheckbox() { return new LightCheckbox(); }
}

class DarkFactory implements GUIFactory {
    public Button createButton()     { return new DarkButton(); }
    public Checkbox createCheckbox() { return new DarkCheckbox(); }
}

// ---------- Client code ----------
class Application {
    private final Button button;
    private final Checkbox checkbox;

    // Depends ONLY on the abstract factory & abstract products
    Application(GUIFactory factory) {
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    void paint() {
        button.render();
        checkbox.render();
    }
}

public class Main {
    public static void main(String[] args) {
        String theme = "dark";

        GUIFactory factory = theme.equals("dark")
                ? new DarkFactory()
                : new LightFactory();

        new Application(factory).paint();
        // Rendering a DARK button
        // Rendering a DARK checkbox
    }
}
```

## ✅ When to use
- Your code must work with **multiple families** of related products.
- You want to **guarantee products from the same family are used together**.
- You want to expose a library of products revealing only interfaces.

## ➕ Advantages
- Products from a factory are **guaranteed to be compatible**.
- Avoids tight coupling between client and concrete products.
- Follows **Single Responsibility** and **Open/Closed** principles.
- Easy to swap whole families (e.g., change theme in one line).

## ➖ Disadvantages
- Many new interfaces and classes → **more complexity**.
- Adding a **new product type** (e.g., `Slider`) requires changing every factory.

---

# 3. Factory Method Pattern

## 📌 Intent
Define an interface for creating an object, but let **subclasses decide which class to instantiate**. Factory Method lets a class defer instantiation to subclasses.

## ❓ Problem
You build a notification system that only supports **Email**. Later you need **SMS** and **Push**. If your code is full of `new EmailNotification()` calls, adding new types means editing everything.

## 💡 Solution
1. Replace direct `new` calls with calls to a **factory method**.
2. Define a **common product interface** (`Notification`).
3. Create **creator classes** that override the factory method to return different concrete products.
4. Client code works with the interface and doesn't care about the concrete class.

## 🧩 Structure

```
┌────────────────────────────┐          ┌─────────────────────┐
│ NotificationService (abstr)│────────► │ Notification (iface)│
│ + createNotification()     │  uses    │ + send(msg)         │
│ + notifyUser(msg)          │          └──────────▲──────────┘
└──────────▲─────────────────┘             ┌───────┴────────┐
      ┌────┴─────┐                   EmailNotification  SMSNotification
 EmailService  SMSService
```

## ☕ Java example

```java
// ---------- Product interface ----------
interface Notification {
    void send(String message);
}

// ---------- Concrete products ----------
class EmailNotification implements Notification {
    public void send(String message) {
        System.out.println("📧 Sending EMAIL: " + message);
    }
}

class SMSNotification implements Notification {
    public void send(String message) {
        System.out.println("📱 Sending SMS: " + message);
    }
}

class PushNotification implements Notification {
    public void send(String message) {
        System.out.println("🔔 Sending PUSH: " + message);
    }
}

// ---------- Creator (declares the factory method) ----------
abstract class NotificationService {

    // The factory method
    protected abstract Notification createNotification();

    // Business logic that relies on the factory method
    public void notifyUser(String message) {
        Notification notification = createNotification();
        notification.send(message);
    }
}

// ---------- Concrete creators ----------
class EmailService extends NotificationService {
    protected Notification createNotification() { return new EmailNotification(); }
}

class SMSService extends NotificationService {
    protected Notification createNotification() { return new SMSNotification(); }
}

class PushService extends NotificationService {
    protected Notification createNotification() { return new PushNotification(); }
}

// ---------- Client code ----------
public class Main {
    public static void main(String[] args) {
        NotificationService[] services = {
            new EmailService(), new SMSService(), new PushService()
        };

        for (NotificationService service : services) {
            service.notifyUser("Your order has shipped!");
        }
    }
}
```

### 🔸 Bonus: *Simple Factory* (very common in practice)

```java
class NotificationFactory {

    private NotificationFactory() {}

    public static Notification create(String type) {
        return switch (type.toLowerCase()) {
            case "email" -> new EmailNotification();
            case "sms"   -> new SMSNotification();
            case "push"  -> new PushNotification();
            default -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}

// Usage
// NotificationFactory.create("sms").send("Hello!");
```

## ✅ When to use
- You don't know beforehand the exact **types/dependencies** of objects your code will work with.
- You want users of your library/framework to **extend its internal components**.
- You want to **reuse existing objects** (pooling) instead of always rebuilding them.

## ➕ Advantages
- Avoids tight coupling between creator and concrete products.
- **Single Responsibility** – product creation is in one place.
- **Open/Closed** – new products without breaking existing code.

## ➖ Disadvantages
- Can lead to **many small subclasses**.
- Slightly more complex than a plain `new` call.

### 🆚 Factory Method vs Abstract Factory
- **Factory Method** → creates **one** product, uses **inheritance** (subclass decides).
- **Abstract Factory** → creates a **family** of products, uses **composition** (a factory object is passed in), and often *contains* several factory methods.

---

# 4. Prototype Pattern

## 📌 Intent
Create new objects by **copying (cloning) an existing object**, called the *prototype*, instead of building from scratch.

## ❓ Problem
Creating some objects is **expensive** (loading from a database, parsing a file, heavy computation) or **complicated** (many fields to set). Also, you sometimes only know the *object's state*, not its concrete class — so you can't easily create a copy from the outside, especially if some fields are private.

## 💡 Solution
1. Declare a common **`copy()` / `clone()`** method on objects.
2. Each class implements it to produce a **copy of itself**.
3. Clients clone a pre-configured **prototype** and then tweak only what differs.
4. You can keep a **prototype registry** (a catalog of ready-made prototypes).

## 🧩 Structure

```
┌───────────────┐   copy()    ┌───────────────┐
│   Prototype   │────────────►│     Copy      │
│ (existing obj)│             │ (new object)  │
└───────────────┘             └───────────────┘
```

## ☕ Java example (copy-constructor approach — safest & clearest)

```java
import java.util.ArrayList;
import java.util.List;

// ---------- Prototype interface ----------
interface Prototype<T> {
    T copy();
}

// ---------- Concrete prototype ----------
class Character implements Prototype<Character> {
    private String name;
    private int health;
    private List<String> weapons;

    public Character(String name, int health, List<String> weapons) {
        this.name = name;
        this.health = health;
        this.weapons = weapons;
    }

    // Copy constructor -> performs a DEEP copy of the list
    private Character(Character other) {
        this.name = other.name;
        this.health = other.health;
        this.weapons = new ArrayList<>(other.weapons);
    }

    @Override
    public Character copy() {
        return new Character(this);
    }

    public void setName(String name)     { this.name = name; }
    public void setHealth(int health)    { this.health = health; }
    public void addWeapon(String weapon) { weapons.add(weapon); }

    @Override
    public String toString() {
        return "Character{name='" + name + "', health=" + health + ", weapons=" + weapons + "}";
    }
}

public class Main {
    public static void main(String[] args) {
        // Expensive-to-build "template" object
        Character orcTemplate = new Character("Orc", 100,
                new ArrayList<>(List.of("axe", "shield")));

        // Quickly create variations
        Character orc1 = orcTemplate.copy();
        Character orc2 = orcTemplate.copy();
        orc2.setName("Orc Warlord");
        orc2.setHealth(250);
        orc2.addWeapon("war hammer");

        System.out.println(orc1);
        // Character{name='Orc', health=100, weapons=[axe, shield]}
        System.out.println(orc2);
        // Character{name='Orc Warlord', health=250, weapons=[axe, shield, war hammer]}
        System.out.println(orcTemplate);
        // Character{name='Orc', health=100, weapons=[axe, shield]}  <- unchanged
    }
}
```

## ☕ Java example 2: Using `Cloneable` and `Object.clone()`

```java
import java.util.ArrayList;
import java.util.List;

class Document implements Cloneable {
    String title;
    List<String> pages = new ArrayList<>();

    Document(String title) { this.title = title; }

    @Override
    public Document clone() {
        try {
            Document copy = (Document) super.clone();      // shallow copy
            copy.pages = new ArrayList<>(this.pages);      // make it DEEP manually
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);                   // can't happen
        }
    }
}
```

> ⚠️ `Object.clone()` is **shallow by default** and widely considered awkward in Java (see *Effective Java*, Item 13). A **copy constructor** or a **copy factory** is usually preferred.

## 🔸 Prototype registry

```java
import java.util.HashMap;
import java.util.Map;

class PrototypeRegistry {
    private final Map<String, Character> items = new HashMap<>();

    public void register(String key, Character prototype) {
        items.put(key, prototype);
    }

    public Character create(String key) {
        Character prototype = items.get(key);
        if (prototype == null) {
            throw new IllegalArgumentException("No prototype for: " + key);
        }
        return prototype.copy();
    }
}
```

## ⚠️ Shallow vs Deep copy

| Type | Behavior |
|---|---|
| **Shallow copy** (`super.clone()`) | Copies the object, but nested objects (lists, other objects) are **shared** between original and copy. |
| **Deep copy** (copy constructor / manual copy) | Copies the object **and everything inside it** — fully independent. |

Choosing wrongly is the **#1 bug** with this pattern.

## ✅ When to use
- Object creation is **costly** (DB/network/computation).
- You need many objects that are **almost identical**.
- You want to avoid a parallel hierarchy of factories.
- Classes to instantiate are specified **at runtime**.

## ➕ Advantages
- Clone objects **without coupling** to their concrete classes.
- Avoids repeated, expensive initialization.
- Alternative to subclassing for configuration presets.
- Produce complex objects conveniently.

## ➖ Disadvantages
- Cloning objects with **circular references** is tricky.
- Deep copies of large object graphs can be slow/heavy.
- Each class must implement/support cloning correctly.

---

# 5. Builder Pattern

## 📌 Intent
Separate the **construction of a complex object** from its representation, so the same construction process can create different representations. Build objects **step by step**.

## ❓ Problem
Consider a `Computer` / `HttpRequest` / `Pizza` with many optional parameters. You end up with:

```java
new Pizza("large", true, false, true, true, false, null, "thin"); // ← what do these mean?!
```

This is the **"telescoping constructor"** problem: huge, unreadable constructors with many optional arguments.

## 💡 Solution
1. Move object construction into a separate **Builder** class (often a `static` nested class).
2. The builder exposes **step methods** (`ram()`, `gpu()`), usually chainable (**fluent interface**).
3. A final **`build()`** method returns the finished (often **immutable**) object.
4. Optionally, a **Director** class defines common build recipes (e.g., "Gaming PC").

## 🧩 Structure

```
 Director ──► Builder
                 │ build()
                 ▼
              Product (immutable)
```

## ☕ Java example (fluent, immutable builder)

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Computer {

    // All fields are final -> object is immutable
    private final String cpu;        // required
    private final int ramGb;         // required
    private final String storage;    // optional
    private final String gpu;        // optional
    private final List<String> extras;

    // private constructor -> can only be created through the Builder
    private Computer(Builder builder) {
        this.cpu = builder.cpu;
        this.ramGb = builder.ramGb;
        this.storage = builder.storage;
        this.gpu = builder.gpu;
        this.extras = Collections.unmodifiableList(new ArrayList<>(builder.extras));
    }

    @Override
    public String toString() {
        return "Computer{cpu='" + cpu + "', ramGb=" + ramGb +
               ", storage='" + storage + "', gpu='" + gpu +
               "', extras=" + extras + "}";
    }

    // ---------- Static nested Builder ----------
    public static class Builder {
        // required
        private final String cpu;
        private final int ramGb;
        // optional (with defaults)
        private String storage = "256GB SSD";
        private String gpu = "Integrated";
        private final List<String> extras = new ArrayList<>();

        public Builder(String cpu, int ramGb) {
            this.cpu = cpu;
            this.ramGb = ramGb;
        }

        public Builder storage(String storage) { this.storage = storage; return this; }
        public Builder gpu(String gpu)         { this.gpu = gpu;         return this; }
        public Builder addExtra(String extra)  { this.extras.add(extra); return this; }

        public Computer build() {
            // Validation happens here, in ONE place
            if (ramGb <= 0) {
                throw new IllegalStateException("RAM must be greater than 0");
            }
            return new Computer(this);
        }
    }
}
```

```java
// ---------- Optional Director ----------
class Director {
    static Computer gamingPc() {
        return new Computer.Builder("Intel i9", 32)
                .storage("2TB NVMe SSD")
                .gpu("RTX 4080")
                .addExtra("RGB cooling")
                .build();
    }

    static Computer officePc() {
        return new Computer.Builder("Intel i3", 8).build();
    }
}

// ---------- Usage ----------
public class Main {
    public static void main(String[] args) {
        Computer custom = new Computer.Builder("AMD Ryzen 7", 16)
                .storage("1TB SSD")
                .build();

        System.out.println(custom);
        System.out.println(Director.gamingPc());
        System.out.println(Director.officePc());
    }
}
```

> 💡 In real projects you can skip the boilerplate with **Lombok**: just annotate your class with `@Builder`. Java **records** (Java 16+) are also great for immutable data, and can be combined with a builder when there are many optional fields.

## ✅ When to use
- Objects have **many optional parameters**.
- You need to build **different representations** of the same thing.
- Construction involves **multiple steps** that must happen in a certain order.
- You want **immutable objects** with validation at build time.

## ➕ Advantages
- **Readable** code, no giant constructors.
- Build objects **step by step**, reuse construction code.
- **Validation** can be done in `build()`.
- Follows **Single Responsibility Principle**.

## ➖ Disadvantages
- More **boilerplate** (extra builder class per product) unless you use Lombok.
- Overkill for simple objects.

---

## 📊 Comparison Table

| Feature | Singleton | Abstract Factory | Factory Method | Prototype | Builder |
|---|---|---|---|---|---|
| **Main goal** | One instance only | Families of related objects | Delegate creation to subclasses | Clone existing objects | Build complex objects stepwise |
| **Creates** | 1 shared object | Many related objects | 1 object (per call) | Copy of an object | 1 complex object |
| **Uses inheritance?** | Rarely | Yes | Yes | Optional | Optional |
| **Complexity** | Low | High | Medium | Medium | Medium |
| **Typical use** | Logger, config | UI themes, DB drivers | Payments, notifications | Game units, templates | Queries, requests, reports |
| **Key benefit** | Controlled access | Consistency of families | Loose coupling | Performance | Readability |

---

## 🧭 How to Choose the Right Pattern

Ask yourself:

```
Do I need exactly ONE instance of a class?
 └─ Yes ──► Singleton

Do I need to create objects, but the exact class is decided at runtime?
 ├─ One product type ──────────────► Factory Method
 └─ Multiple related product types ─► Abstract Factory

Is creating the object expensive, or do I need many near-identical copies?
 └─ Yes ──► Prototype

Does the object have many parts / optional parameters / build steps?
 └─ Yes ──► Builder
```

---

## 🚫 Common Mistakes

1. **Overusing Singleton** – turning everything into a global. Prefer dependency injection.
2. **Using a pattern "just because"** – don't add a Factory if a simple constructor is enough (KISS / YAGNI).
3. **Shallow copying in Prototype** – leads to shared mutable state bugs.
4. **Forgetting thread safety** in Singleton (missing `volatile` / `synchronized`).
5. **Confusing Factory Method with Abstract Factory** – remember: *one product* vs *family of products*.
6. **Giant Builders** – if your builder has 50 methods, the object probably needs to be split up.
7. **Breaking Singleton with reflection/serialization** – use an `enum` Singleton to be safe.

---

## 🗂️ Suggested Repository Structure

```
creational-design-patterns/
├── README.md
└── src/
    └── com/example/patterns/
        ├── singleton/
        │   ├── Logger.java
        │   ├── ConfigManager.java
        │   └── AppSettings.java
        ├── abstractfactory/
        │   └── AbstractFactoryDemo.java
        ├── factorymethod/
        │   └── FactoryMethodDemo.java
        ├── prototype/
        │   └── PrototypeDemo.java
        └── builder/
            ├── Computer.java
            └── BuilderDemo.java
```

> ▶️ **How to run** (Java 17+):
> ```bash
> javac -d out src/com/example/patterns/singleton/*.java
> java -cp out com.example.patterns.singleton.Main
> ```
> Remember: each file may contain only **one `public` class** whose name matches the file name. Put the `Main` class in its own file when copying the examples.

---

## 📚 References

- **Design Patterns: Elements of Reusable Object-Oriented Software** – Gamma, Helm, Johnson, Vlissides (GoF)
- **Effective Java** – Joshua Bloch (Items 1, 2, 3, 13)
- **Head First Design Patterns** – Eric Freeman & Elisabeth Robson
- [Refactoring.Guru – Design Patterns (Java)](https://refactoring.guru/design-patterns/java)
- [SourceMaking – Design Patterns](https://sourcemaking.com/design_patterns)
- [Baeldung – Creational Design Patterns](https://www.baeldung.com/creational-design-patterns)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/add-unit-tests`
3. Commit your changes: `git commit -m "Add unit tests for Singleton"`
4. Push to the branch: `git push origin feature/add-unit-tests`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use it for learning and teaching.

---

⭐ **If this guide helped you, please give the repo a star!**
