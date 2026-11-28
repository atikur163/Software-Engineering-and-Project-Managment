**Name:** MD ATIKUR RAHMAN  
**ID:** IT24026  
**Department:** Department of ICT, MBSTU

---

# Software Design: Questions and Model Answers



## Q1. Software Design Fundamentals — [4 Marks]

**a) Define software design and briefly describe its two major stages: Architectural Design and Detailed Design. (2)**

**Answer:**

**Software design** is the process of transforming requirements into a structured blueprint from which code can be written. (0.5)

- **Architectural Design (high-level):** Defines the major components of the system, their relationships and interactions, e.g., layers and subsystems. (0.75)
- **Detailed Design (low-level):** Specifies the internals of each component: classes, methods, data structures, algorithms and interfaces. (0.75)

**b) Explain the concepts of Modularity, Decomposition, Low Coupling, and High Cohesion in software design. (2)**

**Answer:** *(0.5 each)*

- **Modularity:** Dividing the system into independent, reusable modules so each can be developed and tested separately.
- **Decomposition:** Breaking a large, complex problem into smaller, simpler sub-problems.
- **Low Coupling:** Minimal dependency between modules, so a change in one has little effect on others.
- **High Cohesion:** Elements inside a module are closely related and focused on a single well-defined task.

---

## Q2. Software Design Quality and Metrics — [4 Marks]

**a) What are software design metrics? Define CBO and WMC. (2)**

**Answer:**

**Design metrics** are measurable values used to assess design quality, such as complexity, maintainability and reusability. (0.5)

- **CBO (Coupling Between Objects):** The number of other classes a class is coupled to. A high CBO reduces maintainability. (0.75)
- **WMC (Weighted Methods per Class):** The sum of the complexities of all methods in a class. A high WMC means the class is complex and more error-prone. (0.75)

**b) Explain the significance of LCOM, RFC, DIT, and NOC in evaluating object-oriented software design quality. (2)**

**Answer:** *(0.5 each)*

- **LCOM (Lack of Cohesion of Methods):** Shows how unrelated a class's methods are. A high value means low cohesion, so the class should probably be split.
- **RFC (Response For a Class):** The number of methods that can potentially execute in response to a message. A high value makes testing and understanding harder.
- **DIT (Depth of Inheritance Tree):** The depth of a class from the root. Deeper trees increase reuse but also complexity and make behavior harder to predict.
- **NOC (Number of Children):** The number of immediate subclasses. A high value means more reuse but greater impact from changes, so more testing is needed.

---

## Q3. Software Architecture and Architectural Styles — [4 Marks]

**a) Define software architecture and mention any two architectural styles. (2)**

**Answer:**

**Software architecture** is the fundamental structure of a system: its components, their relationships and interactions, and the principles governing its design. (1)

Two styles: **Layered Architecture** and **Event-Based Architecture** (others: Client-Server, Pipe-and-Filter, MVC). (1)

**b) Explain the basic concepts of Layered Architecture and Event-Based Architecture. (2)**

**Answer:**

- **Layered Architecture (1):** The system is organized into layers (Presentation → Business Logic → Data Access → Database), and each layer uses only the layer below it. This gives separation of concerns, easier maintenance and replaceable layers.
- **Event-Based Architecture (1):** Components communicate by publishing and subscribing to **events**, usually via an event bus or broker, instead of calling each other directly. This gives loose coupling and asynchronous processing. Examples: GUI click handling, notification systems.

---

## Q4. GoF Design Patterns — [4 Marks]

**a) What is a software design pattern? Classify GoF design patterns into their three major categories with one example from each category. (2)**

**Answer:**

A **design pattern** is a proven, reusable solution to a commonly recurring software design problem. (0.5)

| Category | Purpose | Example |
|---|---|---|
| **Creational** | Object creation mechanisms | Singleton |
| **Structural** | Composition and relationships of classes/objects | Adapter |
| **Behavioral** | Communication and responsibility among objects | Observer |

*(1.5)*

**b) Explain the purpose of any two of the following design patterns: Strategy, Observer, Adapter, and Facade. (2)**

**Answer:**

- **Strategy (1):** Encapsulates multiple algorithms in separate classes so they can be swapped at runtime. Example: choosing a payment method (card/mobile banking).
- **Observer (1):** When a subject's state changes, all dependent observers are notified automatically. Example: subscribers get notified when a YouTube channel uploads a video.

---

## Q5. Creational and Behavioral Design Patterns — [4 Marks]

**a) Define Factory Method and Singleton design patterns. (2)**

**Answer:**

- **Factory Method (1):** Defines an interface/method for creating objects, but lets subclasses decide which concrete class to instantiate. Client code does not depend on specific classes.
- **Singleton (1):** Ensures a class has **only one instance** and provides a global access point to it. Examples: database connection, logger.

**b) Explain the working principles of the Template Method and Command design patterns. (2)**

**Answer:**

- **Template Method (1):** The superclass defines the skeleton of an algorithm; subclasses override certain steps without changing the order of the steps. Example: data processing: open → read → process → close.
- **Command (1):** Wraps a request/action in an **object**, decoupling the sender from the executor. This enables queuing, logging and **undo/redo**. Example: text editor undo, remote control buttons.

---

## Q6. Enterprise Application Architecture — [4 Marks]

**a) Define Domain Model and Service Layer patterns. (2)**

**Answer:**

- **Domain Model (1):** A network of objects that holds both the data and behavior (rules, validation) of the business. Each object represents a real-world entity such as Order or Customer.
- **Service Layer (1):** Defines the application's boundary and the set of available business operations. It sits above the domain model, coordinates transactions and tasks, and keeps logic separate from clients.

**b) Explain Object-Relational Mapping (ORM) and the role of Data Mapper in Enterprise Application Architecture. (2)**

**Answer:**

- **ORM (1):** A technique for converting data between an object-oriented model and a relational database (object ↔ table, attribute ↔ column). Developers work with objects instead of writing raw SQL. Examples: Hibernate, Django ORM.
- **Data Mapper (1):** A mediating layer between domain objects and the database. Objects and the DB are unaware of each other; the mapper transfers data between them, keeping the domain model independent of the database.

---

## Q7. Object-Relational Mapping Patterns — [4 Marks]

**a) What are Identity Field and Foreign Key Mapping? (2)**

**Answer:**

- **Identity Field (1):** Stores the database **primary key** in the in-memory object to maintain the link between the object and its table row. Example: an `id` field.
- **Foreign Key Mapping (1):** Maps **associations** between objects (one-to-one/one-to-many) using foreign keys in tables. Example: `customer_id` in the Order table.

**b) Explain Association Table Mapping and briefly describe the purpose of inheritance mapping in ORM. (2)**

**Answer:**

- **Association Table Mapping (1):** Represents a **many-to-many** relationship using a separate **junction table** holding foreign keys to both tables. Example: an `Enrollment` table linking Student and Course.
- **Inheritance Mapping (1):** Maps an object-oriented inheritance hierarchy onto relational tables. Three types: *Single Table, Class Table (Joined), Concrete Table Inheritance*.

---

## Q8. Presentation Logic Patterns — [4 Marks]

**a) Define Model-View-Controller (MVC) and identify its three main components. (2)**

**Answer:**

**MVC** divides an application into three parts to separate presentation from business logic. (0.5)

- **Model:** Data and business logic.
- **View:** Displays data/UI.
- **Controller:** Receives user input and controls the Model and View. *(1.5)*

**b) Explain the differences between Page Controller and Front Controller patterns. (2)**

**Answer:**

| Aspect | Page Controller | Front Controller |
|---|---|---|
| Request handling | One controller per page/action | A **single** controller handles all requests |
| Common logic (auth, logging) | Repeated in each controller | Centralized in one place |
| Complexity | Simple, suited to small applications | More complex, suited to large applications |
| Example | ASP.NET Web Forms | Spring MVC DispatcherServlet |

---

## Q9. User Interface Design Principles — [4 Marks]

**a) Mention any four fundamental principles of User Interface (UI) design. (2)**

**Answer:** *(0.5 each)*

1. **Consistency**
2. **Recoverability**
3. **User Guidance**
4. **User Diversity**

**b) Explain the importance of Recoverability, User Guidance, and User Diversity in UI design. (2)**

**Answer:**

- **Recoverability:** Users can return to a previous state through undo, confirmation or error correction, reducing fear of losing data.
- **User Guidance:** Help, tooltips, meaningful error messages and feedback show users what to do next.
- **User Diversity:** Supports novice/expert users, users with disabilities, and different languages and skill levels (shortcuts, large fonts, accessibility features), making the system usable by everyone.

---

## Q10. User Interface Interaction Modalities — [4 Marks]

**a) List any four UI interaction modalities. (2)**

**Answer:** *(0.5 each)*

1. Direct Manipulation
2. Menu Selection
3. Form Fill-in
4. Command Language (also: Natural Language)

**b) Explain the concepts of Direct Manipulation and Form Fill-in with suitable examples. (2)**

**Answer:**

- **Direct Manipulation (1):** Users act directly on visible on-screen objects (drag, drop, resize) and see results immediately. Examples: file drag-and-drop, resizing an image in Photoshop.
- **Form Fill-in (1):** Users enter data into predefined fields; ideal for collecting structured data. Examples: registration form, online admission/login form.

---




