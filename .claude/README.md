# Claude Agent Configuration

This directory contains Claude-specific configuration for a layered architecture project template. It provides comprehensive guidelines, specialized agents, and reusable skills for developing full-stack applications with a React frontend and .NET Core backend.

## Structure

```
.claude/
├── instructions.md          # Main architectural guidelines
├── agents/                  # Specialized agents for each layer
│   ├── csharp-agent.md     # Modern C# development practices
│   ├── core-agent.md       # Core library patterns
│   ├── app-agent.md        # Application layer (API, hosting)
│   ├── orchestrator-agent.md  # Multi-service coordination
│   ├── logic-agent.md      # Business logic layer
│   ├── repository-agent.md # Data access layer
│   ├── database-agent.md   # EF Core and database schema
│   └── frontend-agent.md   # React application development
├── skills/                  # Reusable implementation guides
│   ├── create-entity.md    # Step-by-step entity creation
│   ├── add-relationship.md # Adding entity relationships
│   └── implement-caching.md # Caching with decorator pattern
└── README.md               # This file
```

## Quick Start

1. **Read Main Instructions**: Start with `.claude/instructions.md` to understand the overall architecture and principles.

2. **Reference Layer-Specific Agents**: When working on a specific layer, refer to the corresponding agent file:
   - Frontend work → `agents/frontend-agent.md`
   - API controllers → `agents/app-agent.md`
   - Business logic → `agents/logic-agent.md`
   - Data access → `agents/repository-agent.md`
   - Database schema → `agents/database-agent.md`
   - Shared utilities → `agents/core-agent.md`

3. **Use Skills for Common Tasks**: Reference skill files for step-by-step guides:
   - Creating a new entity → `skills/create-entity.md`
   - Adding relationships → `skills/add-relationship.md`
   - Implementing caching → `skills/implement-caching.md`

## Architecture Overview

This template follows a clean, layered architecture with strict unidirectional dependency flow:

```
Frontend (React)
    ↓
Backend API (App Layer)
    ↓
Business Logic (Logic Layer)
    ↓
Data Access (Repository Layer)
    ↓
Database (Database Layer)
    ↑
Core Library (Shared by all layers)
```

### Key Principles

1. **Separation of Concerns**: Each layer has a single, well-defined responsibility
2. **Dependency Inversion**: Layers depend on abstractions (interfaces), not concrete implementations
3. **Result Pattern**: Explicit error handling with `QueryResult<T>` and `CommandResult`
4. **Async/Await**: All I/O operations are asynchronous with cancellation support
5. **Immutability**: Prefer immutable data structures using `record` types
6. **Type Safety**: Strong typing throughout (C# and TypeScript)

## Agents

### C# Agent (`agents/csharp-agent.md`)
**Parent for all backend agents**

- Modern C# features (records, primary constructors, pattern matching)
- Async/await best practices
- ValueTask vs Task guidance
- Result Pattern over exceptions
- LINQ and functional programming

### Core Agent (`agents/core-agent.md`)
**Applies to**: Core library projects

- Cross-cutting concerns
- Shared models and DTOs
- Result Pattern implementation
- Extension methods
- Zero dependencies on other projects

### App Agent (`agents/app-agent.md`)
**Applies to**: Application layer (API, background workers)

- Dependency injection and composition root
- API controllers and HTTP concerns
- Configuration management
- Error handling middleware
- Orchestrator pattern

### Orchestrator Agent (`agents/orchestrator-agent.md`)
**Applies to**: Orchestrator classes in App layer

- Multi-service coordination
- Saga pattern for distributed transactions
- Compensating transactions
- Pipeline pattern
- Complex workflow management

### Logic Agent (`agents/logic-agent.md`)
**Applies to**: Business logic layer

- Business rules and validation
- Domain model mapping
- Unit of Work for transactions
- Expression visitors for complex queries
- Stateless service design

### Repository Agent (`agents/repository-agent.md`)
**Applies to**: Data access layer

- CRUD operations with Result Pattern
- QueryResult for reads, CommandResult for writes
- Async repository methods
- Decorator pattern for caching
- Efficient querying (AsNoTracking, Include, projections)

### Database Agent (`agents/database-agent.md`)
**Applies to**: Database schema and EF Core

- POCO entity definitions
- Fluent API configuration
- Migration management
- Seed data strategies
- Performance optimization (indexes, column types)

### Frontend Agent (`agents/frontend-agent.md`)
**Applies to**: React application

- Component-based architecture
- TypeScript and type safety
- State management (local, global, server)
- API service layer
- Custom hooks
- Performance optimization

## Skills

### Create Entity (`skills/create-entity.md`)
Complete guide to creating a new entity across all layers:
1. Database entity and configuration
2. EF Core migration
3. Repository interface and implementation
4. Logic service with business rules
5. API controller
6. DI registration

### Add Relationship (`skills/add-relationship.md`)
Guide to adding relationships between entities:
- One-to-Many relationships
- Many-to-Many relationships (with explicit join table)
- One-to-One relationships
- Eager loading and projections
- Migration generation

### Implement Caching (`skills/implement-caching.md`)
Decorator pattern caching implementation:
- In-memory vs distributed cache
- Cache service abstraction
- Cached repository decorator
- Cache invalidation strategies
- Cache warming and refresh patterns

## Usage Examples

### Example 1: Creating a New Feature

When adding a new "Product" feature:

1. Read `skills/create-entity.md`
2. Follow step-by-step to create Product entity in Database layer
3. Reference `agents/database-agent.md` for EF Core configuration
4. Reference `agents/repository-agent.md` for repository implementation
5. Reference `agents/logic-agent.md` for business logic
6. Reference `agents/app-agent.md` for API controller

### Example 2: Adding Relationships

When adding "User has many Orders" relationship:

1. Read `skills/add-relationship.md`
2. Follow the "One-to-Many" section
3. Update entities and configurations per `agents/database-agent.md`
4. Update repository queries per `agents/repository-agent.md`
5. Update logic mappings per `agents/logic-agent.md`

### Example 3: Optimizing Performance

When adding caching to frequently accessed data:

1. Read `skills/implement-caching.md`
2. Choose cache strategy (in-memory or distributed)
3. Follow decorator pattern implementation
4. Reference `agents/repository-agent.md` for integration

## Customization

To adapt this template for a new project:

1. **Global Find/Replace**: Remove domain-specific references (e.g., "Trading" → "YourProject")
2. **Adjust Folder Names**: Update paths in agent `Applies To` sections
3. **Add Custom Agents**: Create new agent files for project-specific concerns
4. **Add Custom Skills**: Document common patterns specific to your domain
5. **Update Patterns**: Modify Result Pattern types if your project uses different error handling

## Best Practices

1. **Read Before Coding**: Always consult the relevant agent before working on a layer
2. **Follow the Flow**: Respect the dependency flow (Frontend → App → Logic → Repository → Database)
3. **Use Result Pattern**: Never throw exceptions for expected failures
4. **Test Each Layer**: Write unit tests for Logic and Repository layers
5. **Keep Layers Pure**: No business logic in App/Repository, no data access in Logic
6. **Document Deviations**: If you must break a rule, document why

## Contributing to This Template

When improving this template:

1. Keep agents focused on their specific layer
2. Make skills actionable with clear steps
3. Provide code examples for every pattern
4. Update this README when adding new agents or skills
5. Test instructions with a real project

## Additional Resources

- [Clean Architecture Principles](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)
- [Entity Framework Core Documentation](https://learn.microsoft.com/en-us/ef/core/)
- [React Best Practices](https://react.dev/learn)
- [Modern C# Features](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/)

---

**Version**: 1.0
**Last Updated**: 2025
**License**: Use freely, adapt as needed for your projects
