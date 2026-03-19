# Skill: Create a New Entity

This skill guides you through creating a new entity in the solution, following the layered architecture from Database → Repository → Logic → App.

## Prerequisites

- Understand the domain and purpose of the entity
- Know what properties and relationships the entity requires
- Have the database connection configured

## Step-by-Step Process

### 1. Database Layer - Create Entity

**File**: `[Project].Database/[Domain]/Entities/[Entity]Entity.cs`

Create the POCO entity class:

```csharp
public sealed class UserEntity
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public required string Email { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }

    // Navigation properties
    public virtual ICollection<OrderEntity> Orders { get; set; } = [];
}
```

### 2. Database Layer - Create Configuration

**File**: `[Project].Database/[Domain]/Configurations/[Entity]EntityConfiguration.cs`

Create the EF Core configuration:

```csharp
public sealed class UserEntityConfiguration : IEntityTypeConfiguration<UserEntity>
{
    public void Configure(EntityTypeBuilder<UserEntity> builder)
    {
        builder.ToTable("Users");

        builder.HasKey(u => u.Id);

        builder.Property(u => u.Id)
            .ValueGeneratedOnAdd();

        builder.Property(u => u.Name)
            .IsRequired()
            .HasMaxLength(100);

        builder.Property(u => u.Email)
            .IsRequired()
            .HasMaxLength(255);

        builder.Property(u => u.CreatedAt)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        builder.HasIndex(u => u.Email)
            .IsUnique();
    }
}
```

### 3. Database Layer - Update DbContext

**File**: `[Project].Database/DbContext/AppDbContext.cs`

Add the DbSet:

```csharp
public DbSet<UserEntity> Users => Set<UserEntity>();
```

### 4. Database Layer - Create Migration

Run the migration command:

```bash
dotnet ef migrations add Add[Entity]Entity --project [Project].Database --startup-project [Project].App.Api
```

Review the generated migration, then apply it:

```bash
dotnet ef database update --project [Project].Database --startup-project [Project].App.Api
```

### 5. Repository Layer - Create Repository Interface

**File**: `[Project].Repository/[Domain]/Contracts/I[Entity]Repository.cs`

```csharp
public interface IUserRepository
{
    ValueTask<QueryResult<UserEntity>> GetByIdAsync(int id, CancellationToken ct);
    ValueTask<QueryResult<List<UserEntity>>> GetAllAsync(CancellationToken ct);
    ValueTask<QueryResult<UserEntity>> GetByEmailAsync(string email, CancellationToken ct);
    Task<CommandResult> InsertAsync(UserEntity entity, CancellationToken ct);
    Task<CommandResult> UpdateAsync(UserEntity entity, CancellationToken ct);
    Task<CommandResult> DeleteAsync(int id, CancellationToken ct);
}
```

### 6. Repository Layer - Create Repository Implementation

**File**: `[Project].Repository/[Domain]/[Entity]Repository.cs`

```csharp
public sealed class UserRepository(
    AppDbContext context,
    ILogger<UserRepository> logger)
    : BaseRepository<AppDbContext>(context, logger), IUserRepository
{
    public async ValueTask<QueryResult<UserEntity>> GetByIdAsync(int id, CancellationToken ct)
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

    // Implement other methods...
}
```

### 7. Logic Layer - Create Domain Model

**File**: `[Project].Logic/[Domain]/Models/[Entity]Detail.cs`

```csharp
public sealed record UserDetail(
    int Id,
    string Name,
    string Email,
    DateTime CreatedAt);

public sealed record CreateUserRequest(
    string Name,
    string Email);

public sealed record UpdateUserRequest(
    string Name,
    string Email);
```

### 8. Logic Layer - Create Logic Interface

**File**: `[Project].Logic/[Domain]/Contracts/I[Entity]Logic.cs`

```csharp
public interface IUserLogic
{
    Task<QueryResult<UserDetail>> GetByIdAsync(int id, CancellationToken ct);
    Task<QueryResult<List<UserDetail>>> GetAllAsync(CancellationToken ct);
    Task<CommandResult> CreateAsync(CreateUserRequest request, CancellationToken ct);
    Task<CommandResult> UpdateAsync(int id, UpdateUserRequest request, CancellationToken ct);
    Task<CommandResult> DeleteAsync(int id, CancellationToken ct);
}
```

### 9. Logic Layer - Create Logic Implementation

**File**: `[Project].Logic/[Domain]/[Entity]Logic.cs`

```csharp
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
        ArgumentNullException.ThrowIfNull(request);

        if (string.IsNullOrWhiteSpace(request.Email))
            return CommandResult.Failure("Email is required");

        var existingUser = await userRepository.GetByEmailAsync(request.Email, ct);
        if (existingUser.IsSuccess)
            return CommandResult.Failure("A user with this email already exists");

        var entity = MapToEntity(request);
        return await userRepository.InsertAsync(entity, ct);
    }

    private static UserDetail MapToDetail(UserEntity entity) =>
        new(entity.Id, entity.Name, entity.Email, entity.CreatedAt);

    private static UserEntity MapToEntity(CreateUserRequest request) =>
        new()
        {
            Name = request.Name,
            Email = request.Email,
            CreatedAt = DateTime.UtcNow
        };
}
```

### 10. App Layer - Create Controller

**File**: `[Project].App.Api/Controllers/[Entity]Controller.cs`

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController(
    IUserLogic userLogic,
    ILogger<UsersController> logger) : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id, CancellationToken ct)
    {
        var result = await userLogic.GetByIdAsync(id, ct);

        return result.Match<IActionResult>(
            onSuccess: user => Ok(user),
            onNoResult: () => NotFound($"User with ID {id} not found."),
            onFailure: error =>
            {
                logger.LogError("Error retrieving user {Id}: {Error}", id, error);
                return StatusCode(500, "An internal server error occurred.");
            }
        );
    }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateUserRequest request, CancellationToken ct)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var result = await userLogic.CreateAsync(request, ct);

        return result.Match<IActionResult>(
            onCommitted: () => CreatedAtAction(nameof(GetById), new { id = request.Id }, request),
            onNotModified: () => Conflict("User already exists."),
            onFailure: error =>
            {
                logger.LogError("Error creating user: {Error}", error);
                return StatusCode(500, "An internal server error occurred.");
            }
        );
    }
}
```

### 11. Dependency Injection - Register Services

**File**: `[Project].App.Api/Program.cs` or extension methods

```csharp
// Register repository
services.AddScoped<IUserRepository, UserRepository>();

// Register logic
services.AddScoped<IUserLogic, UserLogic>();
```

### 12. Test the Endpoint

Use Swagger, Postman, or curl to test:

```bash
# Get all users
curl http://localhost:5000/api/users

# Get user by ID
curl http://localhost:5000/api/users/1

# Create user
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com"}'
```

## Checklist

- [ ] Created entity class in Database layer
- [ ] Created entity configuration with Fluent API
- [ ] Added DbSet to DbContext
- [ ] Generated and applied migration
- [ ] Created repository interface
- [ ] Implemented repository with Result Pattern
- [ ] Created domain models in Logic layer
- [ ] Created logic interface
- [ ] Implemented logic with business rules
- [ ] Created API controller
- [ ] Registered services in DI container
- [ ] Tested endpoints with sample data

## Common Pitfalls

- Forgetting to add indexes for frequently queried columns
- Not validating business rules in Logic layer
- Using entity classes directly in controllers instead of DTOs
- Not handling all Result Pattern cases (Success, Failure, NoResult)
- Forgetting to register services in DI container
