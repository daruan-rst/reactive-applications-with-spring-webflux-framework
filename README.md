
# Reactive Applications with Spring WebFlux

Repository containing practical exercises, code examples, and implementations developed while following the Udemy course [Reactive Applications with Spring WebFlux Framework](https://www.udemy.com/course/reactive-applications-with-spring-webflux-framework/), by Sergey Kargopolov.

The course focuses on building reactive, non-blocking REST APIs using Spring WebFlux, Project Reactor, Spring Data R2DBC, and Spring Security.

## Topics Covered

### 1. Introduction to Reactive Programming
- Imperative vs. reactive programming.
- Traditional blocking applications with Spring MVC.
- Thread-per-request architecture.
- Limitations of blocking I/O.
- Reactive Streams specification.
- Publishers, subscribers, and data streams.
- Backpressure and non-blocking execution.
- Introduction to Project Reactor.

### 2. Spring WebFlux Fundamentals
- Creating reactive Spring Boot applications.
- Spring WebFlux architecture.
- Configuring reactive applications.
- Understanding `Mono` and `Flux`.
- Building REST controllers.
- Handling HTTP requests and responses.
- Using `@RestController`, `@GetMapping`, and `@PostMapping`.
- Reading request bodies with `@RequestBody`.
- Handling query parameters with `@RequestParam`.
- Returning `ResponseEntity` with custom HTTP status codes.
- Request validation with Bean Validation.

### 3. Reactive Database Integration
- Configuring H2 database.
- Database schema initialization.
- Spring Data R2DBC.
- Creating entity classes.
- Implementing `ReactiveCrudRepository`.
- Performing non-blocking database operations.
- Reactive data persistence and retrieval.

### 4. Service Layer and REST API Development
- Implementing business logic with reactive services.
- Dependency injection and constructor-based injection.
- Creating and retrieving users.
- Mapping entities to response DTOs.
- Handling empty reactive publishers.
- Implementing pagination with `Pageable`.
- Returning paginated results using `Flux`.

### 5. Error Handling
- Handling reactive exceptions with `onErrorMap()`.
- Transforming database exceptions.
- Handling duplicate key and data integrity violations.
- Centralized exception handling.
- Using `@RestControllerAdvice`.
- Using `@ExceptionHandler`.
- Customizing validation error responses.

### 6. Spring Security
- Securing reactive Spring WebFlux applications.
- Configuring Spring Security for reactive applications.
- Understanding authentication and authorization.
- Encrypting user passwords.
- Implementing user login.
- Protecting REST API endpoints.

### 7. JSON Web Tokens (JWT)
- Generating JSON Web Tokens.
- Understanding JWT structure and claims.
- Implementing token-based authentication.
- Validating JWT signatures and expiration.
- Extracting information from token claims.
- Securing communication with JWT.

### 8. Method-Level Security
- Implementing method-level authorization.
- Using security annotations.
- Configuring authorization rules.
- Working with Spring Security expressions (SpEL).

### 9. Server-Sent Events (SSE)
- Understanding Server-Sent Events.
- Implementing reactive event streams.
- Streaming server-side events to HTTP clients.

### 10. Reactive WebClient
- Introduction to Spring WebClient.
- Making non-blocking HTTP requests.
- Consuming external REST APIs.
- Working with reactive HTTP responses.

### 11. Testing Reactive Applications
- Testing reactive REST controllers.
- Web layer testing.
- Unit testing service layer components.
- Testing reactive database operations.
- Validating reactive application behavior.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Java | Programming language |
| Spring Boot | Application framework |
| Spring WebFlux | Reactive web framework |
| Project Reactor | Reactive programming library |
| Spring Data R2DBC | Reactive database access |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| H2 Database | In-memory relational database |
| Maven | Dependency management and build automation |
| Postman | REST API testing |
| JUnit | Automated testing |

## Repository Structure

The repository contains separate projects and exercises organized around the different topics covered throughout the course.

- `reactive-applications-with-spring-webflux-framework/` - Main Spring WebFlux application.
- `WebClientDemo/` - Reactive HTTP client examples.
- `Javascriptwebclient/` - JavaScript WebClient-related exercises.
- `photo-albums/` - Additional application exercises.

## Learning Objectives

By completing the exercises in this repository, the main objectives are to:

- Understand the differences between traditional and reactive application architectures.
- Build non-blocking REST APIs with Spring WebFlux.
- Work with asynchronous data streams using `Mono` and `Flux`.
- Integrate reactive applications with databases using R2DBC.
- Implement authentication and authorization with Spring Security.
- Generate and validate JWT tokens.
- Consume external APIs using WebClient.
- Handle errors throughout reactive pipelines.
- Write automated tests for reactive applications.

## Course Information

- **Course:** [Reactive Applications with Spring WebFlux Framework](https://www.udemy.com/course/reactive-applications-with-spring-webflux-framework/)
- **Instructor:** Sergey Kargopolov
- **Platform:** Udemy
- **Repository:** [daruan-rst/reactive-applications-with-spring-webflux-framework](https://github.com/daruan-rst/reactive-applications-with-spring-webflux-framework)

---

*This repository serves as a practical reference for learning and experimenting with reactive application development in the Spring ecosystem.*
