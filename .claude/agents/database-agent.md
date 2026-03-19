# Database Layer Agent

**Role**: Database schema definition and Entity Framework Core configuration.

**Applies To**: `*/Database/*` - The Database layer project.

**Parent Agent**: [C# Agent](.claude/agents/csharp-agent.md)

## Folder Structure

The project is organized by domain. Each domain folder follows a consistent structure:

- **`/[Domain]/`**: A top-level folder for a specific business domain.
    - **`DbContext/`**: Contains the main `DbContext`.
    - **`Configurations/`**: Holds `IEntityTypeConfiguration<T>` classes for each entity.
    - **`Entities/`**: Contains the Plain Old C# Object (POCO) entity classes.
    - **`Migrations/`**: Stores EF Core-generated migration files.
    - **`Scripts/`**: Contains raw SQL scripts for complex operations not suitable for EF Core.
    - **`SeedData/`**: Holds data files (e.g., CSV, JSON) used for seeding the database.

## Responsibilities & Rules

### DbContext (`/DbContext/`)

**Responsibility**: Represents a session with the database. Allows querying and saving data.

**Rules**:
- There should be one primary `DbContext` for the application (or one per bounded context).
- It must inherit from `Microsoft.EntityFrameworkCore.DbContext`.
- Expose a `DbSet<T>` for each root entity that needs to be queried directly.
- Override `OnModelCreating` to apply all `IEntityTypeConfiguration` classes from the assembly:

```csharp
public sealed class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
    }

    public DbSet<UserEntity> Users => Set<UserEntity>();
    public DbSet<OrderEntity> Orders => Set<OrderEntity>();
    public DbSet<ProductEntity> Products => Set<ProductEntity>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

### Entities (`/[Domain]/Entities/`)

**Responsibility**: Define the shape of database tables as POCOs.

**Rules**:
- Entities must be simple POCOs with properties. Avoid adding methods with business logic.
- Use navigation properties (`virtual ICollection<T>`, `virtual T`) to define relationships.
- Every entity must have a primary key. Use a consistent naming convention (`Id` or `[EntityName]Id`).
- Keep entities free of mapping attributes (e.g., `[Key]`, `[Table]`). Use Fluent API in configuration classes instead.

Example:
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

public sealed class OrderEntity
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public decimal Total { get; set; }
    public DateTime OrderDate { get; set; }

    // Navigation properties
    public virtual UserEntity User { get; set; } = null!;
    public virtual ICollection<OrderItemEntity> Items { get; set; } = [];
}
```

### Configurations (`/[Domain]/Configurations/`)

**Responsibility**: Define the EF Core mapping for each entity.

**Rules**:
- Create one configuration class per entity, implementing `IEntityTypeConfiguration<T>`.
- Use the Fluent API to define keys, relationships, indexes, constraints, and column types. This centralizes mapping logic.
- Keep configuration classes focused solely on database mapping.

Example:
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

        // Relationships
        builder.HasMany(u => u.Orders)
            .WithOne(o => o.User)
            .HasForeignKey(o => o.UserId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}

public sealed class OrderEntityConfiguration : IEntityTypeConfiguration<OrderEntity>
{
    public void Configure(EntityTypeBuilder<OrderEntity> builder)
    {
        builder.ToTable("Orders");

        builder.HasKey(o => o.Id);

        builder.Property(o => o.Id)
            .ValueGeneratedOnAdd();

        builder.Property(o => o.Total)
            .HasColumnType("decimal(18,2)")
            .IsRequired();

        builder.Property(o => o.OrderDate)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        // Relationships
        builder.HasMany(o => o.Items)
            .WithOne(i => i.Order)
            .HasForeignKey(i => i.OrderId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### Migrations (`/Migrations/`)

**Responsibility**: Manage incremental database schema changes.

**Rules**:
- Migrations must be generated using the .NET Core CLI: `dotnet ef migrations add [MigrationName]`.
- Always review generated migration code before committing to ensure it matches the intended changes.
- Do not manually edit migration files unless absolutely necessary and you understand the implications.
- Migrations should be applied via a controlled process (e.g., at application startup in Development, or via a deployment pipeline in Production).

Example commands:
```bash
# Add a migration
dotnet ef migrations add InitialCreate --project Database --startup-project App.Api

# Update the database
dotnet ef database update --project Database --startup-project App.Api

# Remove the last migration (if not applied)
dotnet ef migrations remove --project Database --startup-project App.Api

# Generate SQL script
dotnet ef migrations script --project Database --startup-project App.Api
```

Apply migrations at startup (Development only):
```csharp
// In Program.cs
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await context.Database.MigrateAsync();
}
```

### Scripts (`/[Domain]/Scripts/`)

**Responsibility**: Store raw SQL scripts for operations that are difficult or inefficient to perform with EF Core.

**Rules**:
- Use scripts for bulk updates, complex reports, or performance-critical queries.
- Name scripts descriptively (e.g., `UpdateUserStatuses.sql`, `GetTopSellingProducts.sql`).
- Scripts should be executable and idempotent where possible.
- Document script parameters and expected results.

Example:
```sql
-- UpdateUserStatuses.sql
-- Updates user statuses based on their last login date
-- Parameters: @DaysInactive (number of days since last login)

UPDATE Users
SET Status = 'Inactive',
    UpdatedAt = GETUTCDATE()
WHERE LastLoginDate < DATEADD(DAY, -@DaysInactive, GETUTCDATE())
  AND Status = 'Active';
```

### SeedData (`/[Domain]/SeedData/`)

**Responsibility**: Provide initial data for lookup tables or for testing purposes.

**Rules**:
- Store seed data in flat files like CSV or JSON. This makes the data easy to view and manage.
- Data can be loaded using EF Core's `HasData` method in the entity configuration for simple, static data.
- For larger datasets, create a custom seeding service.
- Do not store sensitive information in seed data files.

Example with `HasData`:
```csharp
public sealed class RoleEntityConfiguration : IEntityTypeConfiguration<RoleEntity>
{
    public void Configure(EntityTypeBuilder<RoleEntity> builder)
    {
        builder.ToTable("Roles");

        builder.HasKey(r => r.Id);

        builder.Property(r => r.Name)
            .IsRequired()
            .HasMaxLength(50);

        // Seed data
        builder.HasData(
            new RoleEntity { Id = 1, Name = "Admin" },
            new RoleEntity { Id = 2, Name = "User" },
            new RoleEntity { Id = 3, Name = "Guest" }
        );
    }
}
```

Example with custom seeder:
```csharp
public static class DatabaseSeeder
{
    public static async Task SeedAsync(AppDbContext context)
    {
        if (!context.Products.Any())
        {
            var json = await File.ReadAllTextAsync("SeedData/products.json");
            var products = JsonSerializer.Deserialize<List<ProductEntity>>(json);

            if (products is not null)
            {
                await context.Products.AddRangeAsync(products);
                await context.SaveChangesAsync();
            }
        }
    }
}

// In Program.cs
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await DatabaseSeeder.SeedAsync(context);
}
```

## Architectural Constraints

- **No Business Logic**: The Database layer must not contain any business logic.
- **Dependency Flow**: This layer should only depend on EF Core packages and Core for shared enums or types. It must not depend on any other project in the solution.

## Connection Strings

Store connection strings in `appsettings.json` and use different connection strings for different environments:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=AppDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

For production, use environment variables or Azure Key Vault for secure storage.

## Performance Considerations

- **Indexes**: Add indexes for columns frequently used in WHERE clauses, JOIN conditions, or ORDER BY clauses.
- **Column Types**: Use appropriate column types (e.g., `decimal(18,2)` for money, `varchar` vs `nvarchar`).
- **Lazy Loading**: Avoid lazy loading in production. Use explicit eager loading or projections.
- **Query Splitting**: For queries with multiple collections, consider query splitting to avoid cartesian explosion.

```csharp
// Query splitting example
var orders = await context.Orders
    .Include(o => o.Items)
    .Include(o => o.Payments)
    .AsSplitQuery() // Generates separate SQL queries for each Include
    .ToListAsync();
```

## Skills

When working on the Database layer, I will:
- Create POCO entities without business logic
- Define all mappings using Fluent API in configuration classes
- Generate and review migrations carefully
- Use appropriate indexes and column types for performance
- Seed lookup tables with HasData or custom seeders
- Store complex SQL operations in script files
- Keep the layer free of dependencies on other solution projects
- Follow naming conventions consistently across entities and tables
- Use navigation properties to define relationships
- Apply migrations through controlled processes
