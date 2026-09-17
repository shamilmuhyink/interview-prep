# Classic Technologies And Business Solutions (CTEBS) Technical Round Questions

> **Interview Format Note:** The interviews typically consist of technical rounds focusing on Java, Spring Boot, Angular, and Database interactions (MSSQL/Oracle). There is a strong emphasis on Core Java fundamentals, live project walkthroughs, and problem-solving puzzles.
> **Skill Set:** Core Java, Spring Boot, Angular, SQL (Joins/Stored Procedures), Hibernate/JPA.
> **Sources:** AmbitionBox, Web Search
> **Note:** Questions are ranked by interview frequency (descending) based on aggregated data.

---

### Q1. [🏢] Tell me about yourself, your skills, and walk me through your recent project architecture.
**Answer:**
- **Project Explanation:** Be prepared to explain the complete architecture of your most recent project, specifically focusing on how the Java/Spring Boot backend connects to the database and the Angular frontend.
- **Skills Highlight:** Emphasize core competencies like Object-Oriented Programming, Spring Boot REST APIs, and database query optimization.
- **Problem Solving:** Mention any complex challenges you faced (e.g., performance bottlenecks) and how you resolved them.

---

### Q2. [🏢] Explain HashMap internals (put/get, treeification) and the difference between HashMap and ConcurrentHashMap.
**Answer:**
- **Internals (Java 8+):** `HashMap` uses an array of Node buckets. `put()` calculates the hash of the key to find the bucket. If a collision occurs, nodes form a linked list. If the list size exceeds a threshold (8), it converts into a Red-Black tree (treeification) to improve search time from O(n) to O(log n).
- **Thread Safety:** `HashMap` is not thread-safe and can cause an infinite loop during concurrent resizing.
- **ConcurrentHashMap:** It is thread-safe and uses lock striping. It locks only the specific bucket being updated using CAS (Compare-And-Swap) and synchronized blocks, allowing high concurrency for reads and other buckets.

---

### Q3. [🏢] What are the four pillars of OOP (Object-Oriented Programming)? Can you provide examples?
**Answer:**
- **Encapsulation:** Hiding internal state and requiring all interaction to be performed through an object's methods (e.g., private fields with public getters/setters).
- **Abstraction:** Hiding complex implementation details and showing only the essential features of an object (e.g., using `interface` or `abstract class`).
- **Inheritance:** A mechanism where a new class derives properties and behaviors from an existing class, promoting code reusability (e.g., `class Manager extends Employee`).
- **Polymorphism:** The ability of an object to take on many forms. Occurs via Method Overloading (compile-time) and Method Overriding (runtime).

---

### Q4. [🏢] Explain the Java 8 Streams API and the difference between filter(), map(), and collect().
**Answer:**
- **Streams API:** A declarative way to process collections of objects. It does not store data but operates on the source data structure.
- **`filter()`:** An intermediate operation that takes a `Predicate` (a boolean condition) and returns a new stream containing only the elements that match the condition.
- **`map()`:** An intermediate operation that takes a `Function` and transforms each element into another object, returning a stream of the new objects.
- **`collect()`:** A terminal operation that triggers the execution of the stream pipeline and accumulates the results into a collection (like `Collectors.toList()`).

---

### Q5. [🏢] Write a SQL query to join two tables and explain what Stored Procedures are.
**Answer:**
- **Stored Procedure:** A prepared SQL code that you can save so the code can be reused over and over again. It is compiled and stored in the database, reducing network traffic and improving performance.
- **Joins:** Used to combine rows from two or more tables based on a related column between them (INNER, LEFT, RIGHT, FULL).

```sql
-- Inner Join Example
SELECT e.employee_id, e.first_name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;

-- Stored Procedure Example (Oracle/MSSQL style)
CREATE PROCEDURE GetEmployeesByDept (@DeptId INT)
AS
BEGIN
    SELECT * FROM employees WHERE department_id = @DeptId;
END;
```

---

### Q6. [🏢] How does authentication work in a Spring Boot application? (JWT/OAuth2)
**Answer:**
- **Definition:** Authentication is the process of verifying who a user is (identity).
- **Mechanism (Spring Security):** When a user logs in, Spring Security's `AuthenticationManager` uses an `AuthenticationProvider` (typically using `UserDetailsService`) to fetch the user record from the database. 
- **Password Hashing:** It compares the hashed password provided by the user (using `BCryptPasswordEncoder`) with the stored hash.
- **JWT (Stateless):** In modern architectures, upon successful authentication, the server generates a JSON Web Token (JWT) and sends it to the client. The client includes this token in the `Authorization` header for subsequent requests, which the server validates using a custom filter (e.g., `JwtRequestFilter`).

---

### Q7. [🏢] Explain Spring Boot Auto-configuration internals. How does it work?
**Answer:**
- **Concept:** Auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added.
- **Mechanism:** The `@SpringBootApplication` annotation implies `@EnableAutoConfiguration`. Spring Boot scans the classpath and looks for configuration classes listed in `META-INF/spring.factories` (or `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` in newer versions).
- **Conditionals:** It uses `@Conditional` annotations (like `@ConditionalOnClass`, `@ConditionalOnMissingBean`) to selectively apply configurations. For example, if it finds Tomcat and Spring Web MVC on the classpath, it automatically configures an embedded web server.

---

### Q8. [🏢] What are the different Database Indexing Strategies (B-Tree, Clustered vs Non-Clustered)?
**Answer:**
- **B-Tree Indexes:** The default indexing structure in most relational databases (MSSQL, Oracle) that stores data in a balanced tree, allowing fast search, insert, and delete operations in logarithmic time.
- **Clustered Index:** Dictates the physical storage order of the data in the table. Because data can only be sorted in one way physically, there can be only one clustered index per table (usually the Primary Key).
- **Non-Clustered Index:** A separate structure from the data rows. It contains the index key values and pointers to the actual data rows. A table can have multiple non-clustered indexes.
- **Covering Index:** A non-clustered index that includes all the columns needed by a query, allowing the database to satisfy the query without ever looking up the actual data rows.

---

### Q9. [🏢] How do you identify and resolve a memory leak in a production Java application?
**Answer:**
- **Identify:** Monitor JVM metrics using tools like Grafana, Prometheus, or JConsole. A classic sign is the Heap memory (specifically the Old Generation) continuously growing after each Garbage Collection cycle until it throws `OutOfMemoryError`.
- **Diagnose:** Capture a Heap Dump using tools like `jmap` or automatically via `-XX:+HeapDumpOnOutOfMemoryError`.
- **Analyze:** Load the dump into Eclipse Memory Analyzer Tool (MAT) to identify the "GC Roots" and find which objects are holding strong references to unused objects.
- **Resolve:** Common culprits are unclosed database connections/streams, static collections (like HashMaps) that grow indefinitely, or thread pools that aren't shut down.

---

### Q10. [🏢] How do you analyze execution plans in MSSQL or Oracle to troubleshoot slow queries?
**Answer:**
- **Execution Plan:** Generate the estimated or actual execution plan (using `EXPLAIN PLAN` in Oracle or `Display Estimated Execution Plan` in MSSQL).
- **Identify Bottlenecks:** Look for costly operations like **Full Table Scans** (or Clustered Index Scans in SQL Server) which indicate an index is missing or not being used.
- **Index Seeks vs. Scans:** Ensure the query is performing Index Seeks rather than Index Scans. 
- **Actions:** Add covering indexes, rebuild fragmented indexes, or rewrite the query (e.g., replace subqueries with JOINs or avoid functions in the WHERE clause).

---

### Q11. [🏢] The JD mentions Factory, Singleton, and Observer patterns. Can you provide real-world examples of where you've used them?
**Answer:**
- **Singleton:** Used for configuration classes, database connection pools, or caching managers where only one instance must exist across the application. (Remember to make it thread-safe using Double-Checked Locking or the Bill Pugh Singleton Design).
- **Factory:** Used when the exact types and dependencies of objects are not known until runtime. For example, a `NotificationFactory` returning an `EmailNotification` or `SMSNotification` based on user preference.
- **Observer:** Used for event-driven architectures. For example, in a Production Planning system, an `InventoryManager` (Observer) listens to `OrderPlaced` events from the `OrderService` (Subject) to automatically update stock levels.

---

### Q12. [🏢] Walk me through a CI/CD pipeline using Jenkins/GitLab CI and how Docker and SonarQube fit into it.
**Answer:**
- **Continuous Integration:** 
  1. A developer pushes code to Git.
  2. The CI server (Jenkins/GitLab CI) triggers a build pipeline.
  3. It compiles the code and runs unit tests.
  4. **SonarQube** is integrated here to perform static code analysis, checking for code smells, bugs, and security vulnerabilities (enforcing a Quality Gate).
- **Continuous Deployment:**
  1. If tests and SonarQube checks pass, the application is packaged (e.g., as a JAR).
  2. A **Docker** image is built using a `Dockerfile` that packages the JAR with the Java runtime.
  3. The image is pushed to a container registry (like Docker Hub or AWS ECR).
  4. The CD pipeline deploys the new Docker container to a staging or production environment (e.g., Kubernetes or Docker Swarm).

---

### Q13. [🏢] How do you create a REST Controller and handle CRUD operations in Spring Boot?
**Answer:**
- **REST Controller:** Uses the `@RestController` annotation which combines `@Controller` and `@ResponseBody`. It handles incoming HTTP requests.
- **CRUD Mapping:** Uses standard HTTP methods mapped via annotations (`@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`).
- **Data Binding:** `@RequestBody` is used to map the JSON payload to a Java object, while `@PathVariable` or `@RequestParam` map URL parameters.

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;

@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    private final EmployeeService service;

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<Employee> createEmployee(@RequestBody Employee employee) {
        return ResponseEntity.ok(service.save(employee));
    }

    @GetMapping("/{id}")
    public ResponseEntity<Employee> getEmployee(@PathVariable Long id) {
        return ResponseEntity.ok(service.findById(id));
    }
}
```

---

### Q14. [🏢] Core Java: Explain the Collections framework. What is the difference between `==` and `.equals()`?
**Answer:**
- **Collections:** A framework that provides an architecture to store and manipulate a group of objects. Key interfaces include `List`, `Set`, and `Map`.
- **Difference:**
  - `==` is an operator that compares object references (memory addresses) to check if they point to the exact same object.
  - `.equals()` is a method (overridden from `Object` class) used to compare the actual content or state of two objects.

| Feature | `==` Operator | `.equals()` Method |
| --- | --- | --- |
| **Type** | Operator | Method |
| **Comparison** | Reference/Memory Address | Object Value/State |
| **Overridable** | No | Yes |

---

### Q15. [🏢] How does Dependency Injection work in Angular?
**Answer:**
- **Definition:** Dependency Injection (DI) is a design pattern where a class requests dependencies from external sources rather than creating them itself.
- **Providers & Injectors:** Angular has its own DI framework. You register a provider (typically a Service) in a module (`@NgModule`) or directly on the service using `@Injectable({ providedIn: 'root' })`.
- **Injection:** You inject the dependency into a component or another service by declaring it in the constructor. Angular's Injector looks up the provider and passes the instance to the component.
- **Singleton:** Services provided at the `root` level are singletons; the same instance is shared across the entire application.

---

### Q16. [🏢] What is the N+1 Query Problem in Hibernate and how do you solve it?
**Answer:**
- **The Problem:** Occurs when you fetch a list of parent entities (1 query) and then iterate through them to access a lazily loaded child collection, triggering a new database query for each child (N queries). This leads to massive performance degradation.
- **The Solution:** 
  1. Use `JOIN FETCH` in your JPQL/HQL query to fetch the parent and child entities in a single query.
  2. Use `@EntityGraph` to dynamically override the fetch strategy for specific queries.
  3. Configure `@BatchSize` to fetch child entities in batches (e.g., IN clauses) rather than one by one.

---

### Q17. [🏢] What is the difference between an Observable and a Promise in Angular (RxJS)?
**Answer:**
- **Observable:**
  - Can emit multiple values over time.
  - Lazy execution; it does not start emitting values until `.subscribe()` is called.
  - Can be cancelled or unsubscribed to prevent memory leaks.
  - Offers a wide variety of operators (e.g., `map`, `filter`, `switchMap`) for powerful data manipulation.
- **Promise:**
  - Emits only a single value (either resolves or rejects).
  - Eager execution; it starts immediately upon creation.
  - Cannot be cancelled once initiated.
  - Native to JavaScript, simpler but less powerful than RxJS Observables.

---

### Q18. [🏢] What is the purpose of a Refresh Token?
**Answer:**
- **Problem:** Access tokens (like JWTs) should have a short lifespan (e.g., 15 minutes) for security reasons to mitigate token theft. However, requiring users to log in every 15 minutes is a poor user experience.
- **Solution:** A **Refresh Token** is issued alongside the access token. It has a much longer lifespan (e.g., 7 days or 30 days). 
- **Usage:** When the access token expires, the client sends the refresh token to a dedicated authentication endpoint to obtain a new access token without requiring the user's credentials again.
- **Security:** Refresh tokens are usually stored securely (e.g., in `httpOnly` cookies) and can be revoked by the server if suspicious activity is detected.

---

### Q19. [🏢] Explain the difference between `git merge` and `git rebase`.
**Answer:**
- **`git merge`:** Integrates the changes from one branch into another by creating a new "merge commit". It preserves the complete, non-linear history of both branches exactly as they happened.
- **`git rebase`:** Moves or combines a sequence of commits to a new base commit. It rewrites the project history by creating brand new commits for each commit in the original branch. This results in a cleaner, perfectly linear history without unnecessary merge commits, but can be dangerous if used on shared public branches.

---

### Q20. [🏢] How do you integrate a Spring Boot backend with an Angular frontend?
**Answer:**
- **CORS Configuration:** The Spring Boot backend must enable Cross-Origin Resource Sharing (CORS) to accept requests from the Angular application (often running on a different port like `localhost:4200`).
- **Angular Services:** Create an Angular service using `HttpClient` to make asynchronous HTTP requests (GET, POST) to the Spring Boot REST endpoints.
- **RxJS Observables:** The `HttpClient` methods return Observables, which the Angular components subscribe to in order to receive the JSON data asynchronously and bind it to the UI.

---

### Q21. [🏢] How do parent and child components communicate in Angular?
**Answer:**
- **Parent to Child:** Using the `@Input()` decorator. The parent binds data to the child's input property in the template.
  - *Example:* `<app-child [data]="parentData"></app-child>`
- **Child to Parent:** Using the `@Output()` decorator with an `EventEmitter`. The child emits an event, and the parent listens for it.
  - *Example:* `<app-child (dataChange)="onDataChange($event)"></app-child>`
- **Parent to Child (ViewChild):** A parent can use `@ViewChild()` to get a reference to the child component instance and directly call its methods or access properties.
- **Shared Service:** Both components can inject a shared service (often using `BehaviorSubject`) to communicate if they are deeply nested or not directly related.

---

### Q22. [🏢] How do you manage complex data flows and component architecture in an Angular application?
**Answer:**
- **Smart vs. Dumb Components:** Separate components into Container/Smart components (which inject services and handle state) and Presentational/Dumb components (which only rely on `@Input()` and `@Output()`).
- **State Management:** For complex apps, use a state management library like NgRx (Redux pattern) or RxJS `BehaviorSubject` in shared services to maintain a single source of truth.
- **Change Detection:** Optimize performance by setting `ChangeDetectionStrategy.OnPush` on dumb components so they only re-render when their input references change.
- **Data Flow:** Always prefer one-way data flow (from parent to child) to make debugging easier and the UI more predictable.

---

### Q23. [🏢] How do you achieve authorization in Angular?
**Answer:**
- **Definition:** Authorization determines what an authenticated user is allowed to see or do (e.g., Admin vs User roles).
- **Route Guards:** Use Angular Route Guards (`CanActivate`, `CanMatch`) to prevent unauthorized users from navigating to specific routes based on their role.
- **Structural Directives:** Use `*ngIf` or create a custom structural directive (e.g., `*appHasRole="['ADMIN']"`) to hide or show UI elements (buttons, links) based on the user's permissions.
- **Interceptor:** While primarily for authentication, an HTTP Interceptor handles `403 Forbidden` responses from the backend, redirecting unauthorized API attempts to an error page or login screen.

---

### Q24. [🏢] Scenario: How would you design a multi-threaded Production Planning Engine or Payroll System to process large datasets concurrently?
**Answer:**
- **Architecture:** Break down the large dataset into smaller chunks or batches. Use a master-worker pattern.
- **ExecutorService:** Utilize `ExecutorService` (e.g., `FixedThreadPool`) to manage a pool of worker threads. Submit chunks of data as `Callable` or `Runnable` tasks.
- **Thread Safety:** Ensure shared resources are accessed safely. Use concurrent collections (like `ConcurrentHashMap`) or avoid shared mutable state entirely by keeping workers stateless.
- **Transaction Management:** For database writes, ensure that each batch is processed in its own transaction, or use a distributed transaction pattern if spanning multiple services.

---

### Q25. [🏢] What is the difference between a shallow copy and a deep copy in Java?
**Answer:**
- **Shallow Copy:** Creates a new object, but inserts references into it to the objects found in the original. The cloned object and original object share references to the same mutable internal objects. Using `Object.clone()` without overriding usually results in a shallow copy.
- **Deep Copy:** Creates a new object and recursively copies all objects it references. The cloned object is completely independent of the original object. 
- **How to achieve Deep Copy:** By manually overriding the `clone()` method to clone nested objects, using serialization (writing to a byte stream and reading back), or using copy constructors.

---

### Q26. [🏢] What is the `UNION` operator in SQL?
**Answer:**
- **Purpose:** The `UNION` operator is used to combine the result sets of two or more `SELECT` statements into a single result set.
- **Rules:** 
  1. Every `SELECT` statement within `UNION` must have the same number of columns.
  2. The columns must have similar data types.
  3. The columns in every `SELECT` statement must be in the same order.
- **UNION vs UNION ALL:** `UNION` removes duplicate rows from the final result set, whereas `UNION ALL` includes all duplicates, making it faster since it skips the distinct sort operation.

---

### Q27. [🏢] What is the `...` (spread/rest) operator in JavaScript/TypeScript?
**Answer:**
- **Spread Operator:** Expands an iterable (like an array or object) into individual elements.
  - *Array Copy:* `let newArr = [...oldArr];` (creates a shallow copy).
  - *Object Merge:* `let merged = {...obj1, ...obj2};`.
- **Rest Parameter:** Collects multiple elements and condenses them into a single array element. Used in function parameters.
  - *Function definition:* `function sum(...numbers) { return numbers.reduce((a, b) => a + b); }`
- **Summary:** The spread operator "unpacks" elements, while the rest parameter "packs" elements into an array.
