# Project-Wide Architecture Guidelines

This document provides the overarching architectural principles, coding standards, and development practices for this solution. All layer-specific rules must align with these guidelines.

## 1. Solution Architecture

The solution follows a clean, layered architecture to ensure separation of concerns, maintainability, and testability. The data and dependency flow is strictly unidirectional:

**Frontend -> Backend API -> Logic -> Repository -> Database**

### Backend Layers:
- **App Layer**: The entry point and composition root. Hosts applications (e.g., API, background worker), handles configuration, dependency injection, and orchestrates business workflows by calling into the Logic layer. It may contain orchestrators to manage complex processes.
- **Logic Layer**: Contains all business logic, rules, and decision-making. It is completely decoupled from data persistence and UI concerns. It consumes repository interfaces to access data.
- **Repository Layer**: The data access layer. Implements interfaces for data operations, abstracting the underlying database technology. It interacts directly with the Database layer.
- **Database Layer**: Defines the database schema using Entity Framework Core, including the `DbContext`, entities, and migrations.
- **Core Library**: A shared library containing cross-cutting concerns like common models, enums, extension methods, and the `ServiceResult<T>` pattern. It is referenced by all other layers but has no dependencies on them.

### Frontend:
- **React Application**: User interface built with React, communicating with the backend via REST APIs or GraphQL.

## 2. General Coding Standards

- **Style**: Follow language-specific best practices (C# conventions for backend, ESLint/Prettier for React).
- **Naming**: Use clear, descriptive names for variables, methods, and classes. All async methods must end with the `Async` suffix (C#) or use async/await consistently (JavaScript/TypeScript).
- **Immutability**: Prefer immutable data transfer objects (DTOs) and models where possible to prevent unintended side effects.
- **Single Responsibility Principle (SRP)**: Each class and method should have one, and only one, reason to change.

## 3. Dependency Management

- **Dependency Injection (DI)**: Use constructor injection to provide dependencies. Register services in the App layer with appropriate lifetimes (Singleton, Scoped, Transient).
- **Interfaces**: All services in the Logic and Repository layers must be abstracted behind interfaces to facilitate DI and unit testing.

## 4. Error Handling and Result Patterns

- Avoid exceptions for control flow; reserve them for truly exceptional cases.
- Exceptions should be caught at the boundaries of architectural layers, logged with structured details, and wrapped in a `ServiceResult<T>.Failure`. Do not let exceptions bubble up without context.
- Favor the Result Pattern over exceptions for expected failures in public methods, following CQRS principles to make error handling explicit and improve performance.
    - Use `ServiceResult` for general operations with success/failure states.
    - Use `CommandResult` for write operations (e.g., Insert, Update, Delete), which distinguishes Committed, Uncommitted, NotModified, or Failure states.
    - Use `QueryResult<T>` for read/query operations, which supports Success, NoResult (not found), or Failure.
- Return `Task<ResultType>` for async public methods to propagate results without throwing.
- Implement `Match` methods for functional handling:
  ```csharp
    return result.Match<QueryResult<List<Entity>>>(
        onSuccess: entities => QueryResult<List<Entity>>.Success(entities.Select(MapToModel).ToList()),
        onFailure: QueryResult<List<Entity>>.Failure,
        onNoResult: QueryResult<List<Entity>>.NoResult
    );
  ```

## 5. Asynchronous Programming

- **Async Everywhere**: Use `async`/`await` for all I/O-bound operations (database access, network calls) to ensure the application is non-blocking and scalable.
- **Cancellation Tokens**: Pass `CancellationToken` through the call stack for long-running operations to allow for graceful cancellation.

## 6. Testing

- **Unit Tests**: Each layer should have comprehensive unit tests. Use mocking frameworks to isolate dependencies.
- **Integration Tests**: Write integration tests to verify interactions between layers, especially between the App, Logic, and Repository layers with an in-memory or test database.
- **Frontend Tests**: Use Jest and React Testing Library for component and integration tests.

## 7. Version Control (Git)

- **Branching**: Use a feature-based branching strategy (e.g., `feature/add-user-authentication`).
- **Commit Messages**: Write clear and concise commit messages. Start with a verb describing the change (e.g., "Feat: Add user creation endpoint"). Reference issue numbers if applicable.
- **Pull Requests (PRs)**: All code must be reviewed via a pull request before being merged into the `main` branch.

## 8. Layer-Specific Rules

For detailed rules applicable to each layer, refer to the corresponding agent files:

- **Frontend**: `.claude/agents/frontend-agent.md`
- **Backend App Layer**: `.claude/agents/app-agent.md`
- **Backend Orchestrator**: `.claude/agents/orchestrator-agent.md`
- **Backend Logic Layer**: `.claude/agents/logic-agent.md`
- **Backend Repository Layer**: `.claude/agents/repository-agent.md`
- **Core Library**: `.claude/agents/core-agent.md`
- **Database Layer**: `.claude/agents/database-agent.md`

## 9. Cross-Cutting Concerns

### Caching
Caching should be implemented at the data access level to optimize performance and reduce database load. The preferred method for adding caching is the **Decorator Pattern**. This pattern keeps the core repositories clean and focused on data access, while the decorator class handles the caching logic.

### Logging
Use structured logging throughout all layers. Log meaningful events, especially errors and critical business operations. Never log sensitive information (passwords, tokens, etc.).

### Security
- **Authentication & Authorization**: Implement at the API layer.
- **Input Validation**: Validate all user input at the API boundary.
- **SQL Injection Prevention**: Use parameterized queries (EF Core does this by default).
- **CORS**: Configure appropriately for frontend-backend communication.
