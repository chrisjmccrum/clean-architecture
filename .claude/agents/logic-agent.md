# Logic Layer Agent

**Role**: Business logic implementation and domain model orchestrator.

**Applies To**: `*/Logic/*` - The Logic layer project.

**Parent Agent**: [C# Agent](.claude/agents/csharp-agent.md)

## Folder Structure

Logic services are organized by domain. Each domain folder should contain the implementation, interface, and related models and helpers.

- **`/[Domain]/`**: A top-level folder for a specific business domain (e.g., `Users`, `Orders`, `Products`).
    - **`Contracts/`**: Contains the interface for the logic service (e.g., `IUserLogic.cs`).
    - **`Extensions/`**: Holds extension methods related to the domain.
    - **`Helpers/` or `Utility/`**: Contains helper classes or utilities, such as an `ExpressionVisitor` for complex query translations.
    - **`Models/`**: Contains domain-specific models or DTOs used by the logic layer.
    - **`[Domain]Logic.cs`**: The concrete implementation of the logic service.

## Responsibilities

- **Business Logic**: Implements all business rules, calculations, and decision-making.
- **Orchestration of Repositories**: Coordinates calls to one or more repositories to fulfill a single, cohesive business operation.
- **Data Mapping**: Maps data between repository-layer entities and logic-layer domain models.
- **Business Validation**: Performs all business-level validation (e.g., "an order cannot be processed if the user is suspended").

## Architectural Constraints

- **Decoupling**: The Logic layer must be completely decoupled from presentation (UI) and data persistence concerns.
- **Dependency Flow**:
    - Depends on Core for shared models and result patterns.
    - Depends on repository **interfaces** from Repository layer, not concrete implementations.
- **No External Dependencies**: Avoid direct dependencies on external libraries for concerns like database access or web frameworks.

## Service Design and Implementation

- **Interface-Based**: All logic services must be defined behind an interface (e.g., `IUserLogic`).
- **Constructor Injection**: Dependencies (repository interfaces, `IUnitOfWork`, `ILogger`) must be provided via constructor injection.
- **Statelessness**: Services should be stateless.
- **Mapping**: Use `private static` mapping methods (e.g., `MapToEntity`, `MapToModel`) to handle the conversion between database entities and logic-layer models.

Example:
```csharp
public interface IUserLogic
{
    Task<QueryResult<UserDetail>> GetByIdAsync(int id, CancellationToken ct);
    Task<CommandResult> CreateAsync(CreateUserRequest request, CancellationToken ct);
}

public sealed class UserLogic(
    IUserRepository userRepository,
    ILogger<UserLogic> logger) : IUserLogic
{
    public async Task<QueryResult<UserDetail>> GetByIdAsync(int id, CancellationToken ct)
    {
        var entityResult = await userRepository.GetByIdAsync(id, ct);

        return entityResult.Match<QueryResult<UserDetail>>(
            onSuccess: entity => QueryResult<UserDetail>.Success(MapToDetail(entity)),
            onFailure: error => QueryResult<UserDetail>.Failure(error),
            onNoResult: QueryResult<UserDetail>.NoResult
        );
    }

    public async Task<CommandResult> CreateAsync(CreateUserRequest request, CancellationToken ct)
    {
        // Business validation
        if (string.IsNullOrWhiteSpace(request.Email))
            return CommandResult.Failure("Email is required");

        // Check if user already exists
        var existingUser = await userRepository.GetByEmailAsync(request.Email, ct);
        if (existingUser.IsSuccess)
            return CommandResult.NotModified();

        var entity = MapToEntity(request);
        return await userRepository.InsertAsync(entity, ct);
    }

    private static UserDetail MapToDetail(UserEntity entity) =>
        new UserDetail(entity.Id, entity.Name, entity.Email, entity.CreatedAt);

    private static UserEntity MapToEntity(CreateUserRequest request) =>
        new UserEntity
        {
            Name = request.Name,
            Email = request.Email,
            CreatedAt = DateTime.UtcNow
        };
}
```

## Error Handling and Result Patterns

The logic layer uses the specialized result patterns from Core to make outcomes explicit.

### QueryResult<T> for Reads
Use for methods that retrieve data. This pattern clearly communicates success, failure, or a "not found" scenario (`NoResult`).

```csharp
public async Task<QueryResult<UserDetail>> GetByIdAsync(int id, CancellationToken ct)
{
    var entityResult = await _userRepository.GetByIdAsync(id, ct);

    return entityResult.Match<QueryResult<UserDetail>>(
        onSuccess: entity => QueryResult<UserDetail>.Success(MapToDetail(entity)),
        onFailure: error => QueryResult<UserDetail>.Failure(error),
        onNoResult: QueryResult<UserDetail>.NoResult
    );
}
```

### CommandResult for Writes
Use for methods that create, update, or delete data. This pattern communicates whether the command was committed, resulted in no change, or failed.

```csharp
public async Task<CommandResult> UpdateAsync(int id, UpdateUserRequest request, CancellationToken ct)
{
    var userResult = await _userRepository.GetByIdAsync(id, ct);
    if (userResult.IsEmptyResult)
        return CommandResult.NotModified();

    var entity = userResult.Value!;
    entity.Name = request.Name;
    entity.Email = request.Email;
    entity.UpdatedAt = DateTime.UtcNow;

    return await _userRepository.UpdateAsync(entity, ct);
}
```

### ServiceResult<T> for Helpers
Use the base `ServiceResult<T>` for internal helper methods that perform operations that can fail but do not directly involve database queries or commands.

```csharp
private static ServiceResult<List<UserDetail>> ParseUsersFromCsv(string csv)
{
    try
    {
        var users = CsvParser.Parse<UserDetail>(csv);
        return ServiceResult<List<UserDetail>>.Success(users);
    }
    catch (Exception ex)
    {
        return ServiceResult<List<UserDetail>>.Failure($"CSV parsing failed: {ex.Message}");
    }
}
```

## Transaction Management with Unit of Work

For business operations that involve multiple repositories and must be atomic, the logic service must use `IUnitOfWork<TContext>`.

```csharp
public sealed class OrderLogic(
    IOrderRepository orderRepository,
    IInventoryRepository inventoryRepository,
    IUnitOfWork<AppDbContext> unitOfWork,
    ILogger<OrderLogic> logger) : IOrderLogic
{
    public async Task<CommandResult> CreateOrderWithInventoryUpdateAsync(
        CreateOrderRequest request,
        CancellationToken ct)
    {
        return await unitOfWork.ExecuteInTransactionAsync(async () =>
        {
            // Create order
            var orderResult = await orderRepository.InsertAsync(
                MapToOrderEntity(request), ct);

            if (!orderResult.IsCommitted)
                return CommandResult.Failure("Order creation failed");

            // Update inventory
            var inventoryResult = await inventoryRepository.DecrementStockAsync(
                request.ProductId, request.Quantity, ct);

            if (!inventoryResult.IsCommitted)
                return CommandResult.Failure("Inventory update failed");

            return CommandResult.Committed(1);
        }, ct);
    }
}
```

## Advanced Querying with Expression Visitors

For scenarios requiring translation of expressions between different types (e.g., from a logic-layer model to a database entity), use an `ExpressionVisitor`.

This pattern allows you to write queries against your domain models while letting the data layer translate them into something EF Core can understand.

```csharp
// Helper class in Logic/Users/Utility/
public sealed class UserExpressionConverter : ExpressionVisitor
{
    public static Expression<Func<UserEntity, bool>> Convert(
        Expression<Func<UserDetail, bool>> expression)
    {
        var converter = new UserExpressionConverter();
        var converted = converter.Visit(expression);
        return (Expression<Func<UserEntity, bool>>)converted;
    }

    // Override Visit methods to map property accesses from UserDetail to UserEntity
}

// Usage in UserLogic
public async Task<QueryResult<List<UserDetail>>> FindAsync(
    Expression<Func<UserDetail, bool>> predicate,
    CancellationToken ct)
{
    var entityPredicate = UserExpressionConverter.Convert(predicate);
    var result = await _userRepository.FindAsync(entityPredicate, ct);

    return result.Match<QueryResult<List<UserDetail>>>(
        onSuccess: entities => QueryResult<List<UserDetail>>.Success(
            entities.Select(MapToDetail).ToList()),
        onFailure: error => QueryResult<List<UserDetail>>.Failure(error),
        onNoResult: QueryResult<List<UserDetail>>.NoResult
    );
}
```

## Validation

- **Business Validation**: All business rules should be validated in the logic layer before calling repositories.
- **Input Validation**: Validate method parameters for null, empty strings, invalid ranges, etc.
- **Domain Rules**: Enforce domain invariants (e.g., "email must be unique", "order total must be positive").

```csharp
public async Task<CommandResult> CreateAsync(CreateUserRequest request, CancellationToken ct)
{
    // Input validation
    ArgumentNullException.ThrowIfNull(request);

    if (string.IsNullOrWhiteSpace(request.Email))
        return CommandResult.Failure("Email is required");

    if (!IsValidEmail(request.Email))
        return CommandResult.Failure("Invalid email format");

    // Business rule validation
    var existingUser = await _userRepository.GetByEmailAsync(request.Email, ct);
    if (existingUser.IsSuccess)
        return CommandResult.Failure("A user with this email already exists");

    // Create user
    var entity = MapToEntity(request);
    return await _userRepository.InsertAsync(entity, ct);
}

private static bool IsValidEmail(string email) =>
    !string.IsNullOrWhiteSpace(email) && email.Contains('@');
```

## Dependency Injection

- **Service Registration**: All logic services must be registered in a `RegisterLogicServices.cs` file or similar extension method.
- **Scoped Lifetime**: Services should be registered with a scoped lifetime (`AddScoped`) to ensure they are created once per request.

```csharp
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddLogicServices(this IServiceCollection services)
    {
        services.AddScoped<IUserLogic, UserLogic>();
        services.AddScoped<IOrderLogic, OrderLogic>();
        services.AddScoped<IProductLogic, ProductLogic>();

        return services;
    }
}
```

## Testing

- **Unit Tests**: Mock repository interfaces to test business logic in isolation.
- **Test Business Rules**: Focus tests on validating business rules and decision-making logic.
- **Test Mappings**: Verify that mappings between entities and domain models are correct.

## Skills

When working on the Logic layer, I will:
- Implement all business logic and validation rules
- Use repository interfaces, never concrete implementations
- Apply Result Pattern consistently for all operations
- Create clear mappings between entities and domain models
- Coordinate multiple repositories using Unit of Work for transactions
- Write stateless, testable services with constructor injection
- Enforce domain invariants and business constraints
- Use expression visitors for complex query translations
- Never access the database directly - always through repository interfaces
