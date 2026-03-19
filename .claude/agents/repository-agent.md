# Repository Layer Agent

**Role**: Data access abstraction and database interaction coordinator.

**Applies To**: `*/Repository/*` - The Repository layer project.

**Parent Agent**: [C# Agent](.claude/agents/csharp-agent.md)

## Folder Structure

Repositories are organized by domain. Each domain folder should contain the repository implementation and its corresponding interface contract.

- **`/[Domain]/`**: A top-level folder for a specific business domain (e.g., `Users`, `Orders`, `Products`).
    - **`Contracts/`**: Contains the interface for the repository (e.g., `IUserRepository.cs`).
    - **`Models/`**: Contains any data transfer objects (DTOs) or models specific to the repository's operations.
    - **`[Domain]Repository.cs`**: The concrete implementation of the repository interface.

## Repository Design

- **Interface-Driven**: Every repository must have an interface defining its contract (e.g., `IUserRepository`). This enables dependency injection and testability.
- **Single Responsibility**: Each repository should be responsible for data access for a single entity or aggregate root.
- **Async by Default**: All methods that perform I/O must be asynchronous and end with the `Async` suffix.
- **No Business Logic**: Repositories are strictly for data access (CRUD, queries). Business logic belongs in the Logic layer.

## Base Repository and SaveChangesAsync

- **Inherit from `BaseRepository`**: All repositories should inherit from a common `BaseRepository<TContext>`. This base class provides a shared `DbContext` instance and transaction-aware functionality.
- **Use `SaveChangesAsync`**: Always use the `protected Task<CommandResult> SaveChangesAsync()` method provided by the `BaseRepository`. This method returns a `CommandResult` (`Committed`, `NotModified`, `Failure`), providing a clear outcome of the save operation. Do not call `_context.SaveChangesAsync()` directly.

Example base repository:
```csharp
public abstract class BaseRepository<TContext>(TContext context, ILogger logger)
    where TContext : DbContext
{
    protected readonly TContext Context = context;
    protected readonly ILogger Logger = logger;

    protected async Task<CommandResult> SaveChangesAsync(CancellationToken ct = default)
    {
        try
        {
            var rows = await Context.SaveChangesAsync(ct);
            return rows > 0
                ? CommandResult.Committed(rows)
                : CommandResult.NotModified();
        }
        catch (DbUpdateConcurrencyException ex)
        {
            Logger.LogError(ex, "Concurrency error saving changes");
            return CommandResult.Failure("A concurrency error occurred");
        }
        catch (DbUpdateException ex)
        {
            Logger.LogError(ex, "Database error saving changes");
            return CommandResult.Failure("A database error occurred");
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Unexpected error saving changes");
            return CommandResult.Failure("An unexpected error occurred");
        }
    }
}
```

## Error Handling: QueryResult<T> and CommandResult

All repository methods must return a specialized `ServiceResult` to provide clear, explicit outcomes.

### Read Operations (Queries)
Methods that retrieve data must return `Task<QueryResult<T>>`.

```csharp
public async Task<QueryResult<UserEntity>> GetByIdAsync(int id, CancellationToken ct)
{
    try
    {
        var entity = await Context.Users
            .AsNoTracking()
            .FirstOrDefaultAsync(u => u.Id == id, ct);

        return entity is not null
            ? QueryResult<UserEntity>.Success(entity)
            : QueryResult<UserEntity>.NoResult();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error retrieving user by ID {Id}", id);
        return QueryResult<UserEntity>.Failure("An error occurred retrieving the user");
    }
}

public async Task<QueryResult<List<UserEntity>>> GetAllAsync(CancellationToken ct)
{
    try
    {
        var entities = await Context.Users
            .AsNoTracking()
            .ToListAsync(ct);

        return entities.Count > 0
            ? QueryResult<List<UserEntity>>.Success(entities)
            : QueryResult<List<UserEntity>>.NoResult();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error retrieving all users");
        return QueryResult<List<UserEntity>>.Failure("An error occurred retrieving users");
    }
}
```

### Write Operations (Commands)
Methods that create, update, or delete data must return `Task<CommandResult>`.

```csharp
public async Task<CommandResult> InsertAsync(UserEntity entity, CancellationToken ct)
{
    try
    {
        ArgumentNullException.ThrowIfNull(entity);

        await Context.Users.AddAsync(entity, ct);
        return await SaveChangesAsync(ct);
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error inserting user");
        return CommandResult.Failure("An error occurred creating the user");
    }
}

public async Task<CommandResult> UpdateAsync(UserEntity entity, CancellationToken ct)
{
    try
    {
        ArgumentNullException.ThrowIfNull(entity);

        Context.Users.Update(entity);
        return await SaveChangesAsync(ct);
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error updating user {Id}", entity.Id);
        return CommandResult.Failure("An error occurred updating the user");
    }
}

public async Task<CommandResult> DeleteAsync(int id, CancellationToken ct)
{
    try
    {
        var entity = await Context.Users.FindAsync(new object[] { id }, ct);
        if (entity is null)
            return CommandResult.NotModified();

        Context.Users.Remove(entity);
        return await SaveChangesAsync(ct);
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error deleting user {Id}", id);
        return CommandResult.Failure("An error occurred deleting the user");
    }
}
```

## Transaction Management

- **Repository-Scoped Transactions**: Individual repository methods operate within their own implicit transaction, managed by the `SaveChangesAsync` call. A repository should only be concerned with its own entity/aggregate root.
- **Unit of Work for Logic Layer**: The `IUnitOfWork<TContext>` is provided by this layer but is intended for consumption by the Logic layer. It should **not** be used within a repository itself. Its purpose is to allow the logic layer to orchestrate atomic operations across *multiple* repositories.

Example Unit of Work:
```csharp
public interface IUnitOfWork<TContext> where TContext : DbContext
{
    Task<CommandResult> ExecuteInTransactionAsync(
        Func<Task<CommandResult>> action,
        CancellationToken ct = default);
}

public sealed class UnitOfWork<TContext>(TContext context, ILogger<UnitOfWork<TContext>> logger)
    : IUnitOfWork<TContext> where TContext : DbContext
{
    public async Task<CommandResult> ExecuteInTransactionAsync(
        Func<Task<CommandResult>> action,
        CancellationToken ct = default)
    {
        await using var transaction = await context.Database.BeginTransactionAsync(ct);

        try
        {
            var result = await action();

            if (result.IsCommitted)
            {
                await transaction.CommitAsync(ct);
                return result;
            }

            await transaction.RollbackAsync(ct);
            return result;
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Error executing transaction");
            await transaction.RollbackAsync(ct);
            return CommandResult.Failure("Transaction failed");
        }
    }
}
```

## Querying Best Practices

- **`AsNoTracking` for Read-Only**: For queries that only read data, use `.AsNoTracking()` to improve performance by disabling change tracking.
- **Efficient Loading**: Avoid N+1 query problems by using eager loading (`.Include()`) for related data or projections (`.Select()`) to shape the result.
- **Parameterized Queries**: Always use parameterized queries (EF Core does this by default). Never concatenate user input into SQL strings.

```csharp
// Good: Eager loading
public async Task<QueryResult<OrderEntity>> GetOrderWithItemsAsync(int id, CancellationToken ct)
{
    try
    {
        var order = await Context.Orders
            .Include(o => o.Items)
            .AsNoTracking()
            .FirstOrDefaultAsync(o => o.Id == id, ct);

        return order is not null
            ? QueryResult<OrderEntity>.Success(order)
            : QueryResult<OrderEntity>.NoResult();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error retrieving order {Id}", id);
        return QueryResult<OrderEntity>.Failure("An error occurred");
    }
}

// Good: Projection
public async Task<QueryResult<List<OrderSummary>>> GetOrderSummariesAsync(CancellationToken ct)
{
    try
    {
        var summaries = await Context.Orders
            .AsNoTracking()
            .Select(o => new OrderSummary
            {
                Id = o.Id,
                Total = o.Items.Sum(i => i.Price * i.Quantity),
                ItemCount = o.Items.Count
            })
            .ToListAsync(ct);

        return summaries.Count > 0
            ? QueryResult<List<OrderSummary>>.Success(summaries)
            : QueryResult<List<OrderSummary>>.NoResult();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error retrieving order summaries");
        return QueryResult<List<OrderSummary>>.Failure("An error occurred");
    }
}
```

## Dependency Injection and Service Registration

- **Domain-Grouped Registration**: Repositories and their `DbContext` are registered in the application's composition root using extension methods grouped by domain.
- **Scoped Lifetime**: Repositories, `DbContext`, and `IUnitOfWork` must be registered with a scoped lifetime to ensure they are handled correctly within a single request or operation.
- **Inject `DbContext`**: The `DbContext` is injected into the repository via constructor injection.

```csharp
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddRepositoryServices(
        this IServiceCollection services,
        string connectionString)
    {
        // Register DbContext
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(connectionString));

        // Register Unit of Work
        services.AddScoped<IUnitOfWork<AppDbContext>, UnitOfWork<AppDbContext>>();

        // Register repositories
        services.AddScoped<IUserRepository, UserRepository>();
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IProductRepository, ProductRepository>();

        return services;
    }
}
```

## Logging

- **Inject `ILogger`**: Inject `ILogger<T>` into repositories to log critical information, especially exceptions.
- **Log on Failure**: When catching an exception, log it with structured details before returning a `Failure` result. This provides context for debugging without exposing raw exceptions to the caller.

```csharp
catch (Exception ex)
{
    Logger.LogError(ex, "Error inserting user with email {Email}", entity.Email);
    return CommandResult.Failure("An error occurred creating the user");
}
```

## Caching with the Decorator Pattern

To keep repositories focused solely on data access, caching must be implemented using the **Decorator Pattern**. This approach wraps a repository with caching logic without modifying the original repository code.

### Implementation Steps

1. **Create a Decorator**: For a repository with the interface `IUserRepository`, create a new class `CachedUserRepository` that also implements `IUserRepository`.

2. **Inject Dependencies**: The decorator class should take two dependencies in its constructor:
   - The concrete repository it is decorating (e.g., `UserRepository`).
   - An abstraction for the caching provider (e.g., `IMemoryCache` or `IDistributedCache`).

3. **Implement Caching Logic**:
   - **Read Methods (`Get...`)**: First, check the cache for the requested data. If found (a cache hit), return the cached data immediately. If not found (a cache miss), call the corresponding method on the decorated repository, store the result in the cache, and then return it.
   - **Write Methods (`Create...`, `Update...`, `Delete...`)**: First, call the corresponding method on the decorated repository to update the database. If the operation is successful, invalidate the relevant entry or entries in the cache to prevent stale data.

4. **Register in Dependency Injection**: In the service registration, register the decorator to wrap the original repository.

Example:
```csharp
public sealed class CachedUserRepository(
    UserRepository innerRepository,
    IMemoryCache cache,
    ILogger<CachedUserRepository> logger) : IUserRepository
{
    private static readonly TimeSpan CacheDuration = TimeSpan.FromMinutes(5);

    public async Task<QueryResult<UserEntity>> GetByIdAsync(int id, CancellationToken ct)
    {
        var cacheKey = $"user:{id}";

        if (cache.TryGetValue(cacheKey, out UserEntity? cached))
        {
            logger.LogDebug("Cache hit for user {Id}", id);
            return QueryResult<UserEntity>.Success(cached!);
        }

        logger.LogDebug("Cache miss for user {Id}", id);
        var result = await innerRepository.GetByIdAsync(id, ct);

        if (result.IsSuccess)
        {
            cache.Set(cacheKey, result.Value!, CacheDuration);
        }

        return result;
    }

    public async Task<CommandResult> UpdateAsync(UserEntity entity, CancellationToken ct)
    {
        var result = await innerRepository.UpdateAsync(entity, ct);

        if (result.IsCommitted)
        {
            var cacheKey = $"user:{entity.Id}";
            cache.Remove(cacheKey);
            logger.LogDebug("Invalidated cache for user {Id}", entity.Id);
        }

        return result;
    }

    // Implement other interface methods similarly...
}

// DI Registration
services.AddScoped<UserRepository>();
services.AddScoped<IUserRepository>(provider =>
    new CachedUserRepository(
        provider.GetRequiredService<UserRepository>(),
        provider.GetRequiredService<IMemoryCache>(),
        provider.GetRequiredService<ILogger<CachedUserRepository>>()));
```

## Skills

When working on the Repository layer, I will:
- Create interface-driven repositories with clear contracts
- Use Result Pattern consistently (QueryResult/CommandResult)
- Inherit from BaseRepository and use its SaveChangesAsync method
- Apply AsNoTracking for read-only queries
- Use eager loading or projections to avoid N+1 queries
- Log all exceptions with structured context
- Never include business logic in repositories
- Implement caching using the Decorator Pattern
- Register repositories with scoped lifetime in DI
- Provide Unit of Work for multi-repository transactions
