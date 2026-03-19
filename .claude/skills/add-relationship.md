# Skill: Add Entity Relationship

This skill guides you through adding a relationship between two existing entities in the solution.

## Types of Relationships

- **One-to-Many**: One User has many Orders
- **Many-to-Many**: Many Students have many Courses
- **One-to-One**: One User has one Profile

## Step-by-Step Process

### One-to-Many Relationship

Example: User (1) → Orders (N)

#### 1. Update Entities

**Parent Entity** (`UserEntity.cs`):
```csharp
public sealed class UserEntity
{
    public int Id { get; set; }
    public required string Name { get; set; }

    // Navigation property
    public virtual ICollection<OrderEntity> Orders { get; set; } = [];
}
```

**Child Entity** (`OrderEntity.cs`):
```csharp
public sealed class OrderEntity
{
    public int Id { get; set; }
    public int UserId { get; set; } // Foreign key
    public decimal Total { get; set; }

    // Navigation property
    public virtual UserEntity User { get; set; } = null!;
}
```

#### 2. Update Configuration

**Parent Configuration** (`UserEntityConfiguration.cs`):
```csharp
public void Configure(EntityTypeBuilder<UserEntity> builder)
{
    builder.ToTable("Users");
    builder.HasKey(u => u.Id);

    // Define relationship
    builder.HasMany(u => u.Orders)
        .WithOne(o => o.User)
        .HasForeignKey(o => o.UserId)
        .OnDelete(DeleteBehavior.Cascade); // Or Restrict, SetNull
}
```

**Child Configuration** (`OrderEntityConfiguration.cs`):
```csharp
public void Configure(EntityTypeBuilder<OrderEntity> builder)
{
    builder.ToTable("Orders");
    builder.HasKey(o => o.Id);

    builder.Property(o => o.UserId)
        .IsRequired();

    // Optionally configure from child side as well
    builder.HasOne(o => o.User)
        .WithMany(u => u.Orders)
        .HasForeignKey(o => o.UserId);
}
```

### Many-to-Many Relationship

Example: Students (N) ↔ Courses (N)

#### 1. Create Join Entity (Explicit)

**Recommended approach** for better control:

```csharp
public sealed class StudentCourseEntity
{
    public int StudentId { get; set; }
    public int CourseId { get; set; }
    public DateTime EnrolledAt { get; set; }

    // Navigation properties
    public virtual StudentEntity Student { get; set; } = null!;
    public virtual CourseEntity Course { get; set; } = null!;
}
```

#### 2. Update Parent Entities

```csharp
public sealed class StudentEntity
{
    public int Id { get; set; }
    public required string Name { get; set; }

    public virtual ICollection<StudentCourseEntity> StudentCourses { get; set; } = [];
}

public sealed class CourseEntity
{
    public int Id { get; set; }
    public required string Name { get; set; }

    public virtual ICollection<StudentCourseEntity> StudentCourses { get; set; } = [];
}
```

#### 3. Configure Join Entity

```csharp
public sealed class StudentCourseEntityConfiguration : IEntityTypeConfiguration<StudentCourseEntity>
{
    public void Configure(EntityTypeBuilder<StudentCourseEntity> builder)
    {
        builder.ToTable("StudentCourses");

        // Composite primary key
        builder.HasKey(sc => new { sc.StudentId, sc.CourseId });

        builder.Property(sc => sc.EnrolledAt)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        // Relationships
        builder.HasOne(sc => sc.Student)
            .WithMany(s => s.StudentCourses)
            .HasForeignKey(sc => sc.StudentId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.HasOne(sc => sc.Course)
            .WithMany(c => c.StudentCourses)
            .HasForeignKey(sc => sc.CourseId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

#### 4. Add DbSet to Context

```csharp
public DbSet<StudentCourseEntity> StudentCourses => Set<StudentCourseEntity>();
```

### One-to-One Relationship

Example: User (1) → UserProfile (1)

#### 1. Update Entities

```csharp
public sealed class UserEntity
{
    public int Id { get; set; }
    public required string Name { get; set; }

    public virtual UserProfileEntity? Profile { get; set; }
}

public sealed class UserProfileEntity
{
    public int Id { get; set; }
    public int UserId { get; set; } // Foreign key
    public string? Bio { get; set; }
    public string? AvatarUrl { get; set; }

    public virtual UserEntity User { get; set; } = null!;
}
```

#### 2. Configure Relationship

```csharp
public sealed class UserEntityConfiguration : IEntityTypeConfiguration<UserEntity>
{
    public void Configure(EntityTypeBuilder<UserEntity> builder)
    {
        builder.ToTable("Users");
        builder.HasKey(u => u.Id);

        builder.HasOne(u => u.Profile)
            .WithOne(p => p.User)
            .HasForeignKey<UserProfileEntity>(p => p.UserId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

## Repository Layer Updates

### Loading Related Data

#### Eager Loading
```csharp
public async ValueTask<QueryResult<UserEntity>> GetByIdWithOrdersAsync(int id, CancellationToken ct)
{
    try
    {
        var entity = await Context.Users
            .Include(u => u.Orders) // Load related orders
            .AsNoTracking()
            .FirstOrDefaultAsync(u => u.Id == id, ct);

        return entity is not null
            ? QueryResult<UserEntity>.Success(entity)
            : QueryResult<UserEntity>.NoResult();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error retrieving user with orders {Id}", id);
        return QueryResult<UserEntity>.Failure("An error occurred");
    }
}
```

#### Multiple Includes
```csharp
var user = await Context.Users
    .Include(u => u.Orders)
        .ThenInclude(o => o.Items) // Nested include
    .Include(u => u.Profile)
    .FirstOrDefaultAsync(u => u.Id == id, ct);
```

#### Projection (Better Performance)
```csharp
public async ValueTask<QueryResult<UserWithOrdersDto>> GetUserSummaryAsync(int id, CancellationToken ct)
{
    try
    {
        var result = await Context.Users
            .Where(u => u.Id == id)
            .Select(u => new UserWithOrdersDto
            {
                Id = u.Id,
                Name = u.Name,
                OrderCount = u.Orders.Count,
                TotalSpent = u.Orders.Sum(o => o.Total)
            })
            .FirstOrDefaultAsync(ct);

        return result is not null
            ? QueryResult<UserWithOrdersDto>.Success(result)
            : QueryResult<UserWithOrdersDto>.NoResult();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Error retrieving user summary {Id}", id);
        return QueryResult<UserWithOrdersDto>.Failure("An error occurred");
    }
}
```

## Logic Layer Updates

### Mapping with Related Data

```csharp
private static UserDetail MapToDetail(UserEntity entity) =>
    new(
        Id: entity.Id,
        Name: entity.Name,
        Email: entity.Email,
        OrderCount: entity.Orders.Count,
        Orders: entity.Orders.Select(MapOrderToSummary).ToList()
    );

private static OrderSummary MapOrderToSummary(OrderEntity order) =>
    new(
        Id: order.Id,
        Total: order.Total,
        OrderDate: order.OrderDate
    );
```

### Creating with Related Data

```csharp
public async Task<CommandResult> CreateOrderAsync(CreateOrderRequest request, CancellationToken ct)
{
    ArgumentNullException.ThrowIfNull(request);

    // Validate user exists
    var userResult = await _userRepository.GetByIdAsync(request.UserId, ct);
    if (userResult.IsEmptyResult)
        return CommandResult.Failure("User not found");

    var orderEntity = new OrderEntity
    {
        UserId = request.UserId,
        Total = request.Items.Sum(i => i.Price * i.Quantity),
        OrderDate = DateTime.UtcNow,
        Items = request.Items.Select(i => new OrderItemEntity
        {
            ProductId = i.ProductId,
            Quantity = i.Quantity,
            Price = i.Price
        }).ToList()
    };

    return await _orderRepository.InsertAsync(orderEntity, ct);
}
```

## Create Migration

```bash
dotnet ef migrations add Add[Entity]Relationship --project [Project].Database --startup-project [Project].App.Api
```

Review the migration:
```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.AddColumn<int>(
        name: "UserId",
        table: "Orders",
        type: "int",
        nullable: false,
        defaultValue: 0);

    migrationBuilder.CreateIndex(
        name: "IX_Orders_UserId",
        table: "Orders",
        column: "UserId");

    migrationBuilder.AddForeignKey(
        name: "FK_Orders_Users_UserId",
        table: "Orders",
        column: "UserId",
        principalTable: "Users",
        principalColumn: "Id",
        onDelete: ReferentialAction.Cascade);
}
```

Apply migration:
```bash
dotnet ef database update --project [Project].Database --startup-project [Project].App.Api
```

## Delete Behaviors

Choose appropriate delete behavior:

- **Cascade**: Delete child records when parent is deleted
  ```csharp
  .OnDelete(DeleteBehavior.Cascade)
  ```

- **Restrict**: Prevent deletion if children exist
  ```csharp
  .OnDelete(DeleteBehavior.Restrict)
  ```

- **SetNull**: Set foreign key to NULL when parent is deleted
  ```csharp
  .OnDelete(DeleteBehavior.SetNull)
  ```

- **NoAction**: Do nothing (database enforces constraint)
  ```csharp
  .OnDelete(DeleteBehavior.NoAction)
  ```

## Performance Considerations

1. **Use projections** when you don't need the full entity graph
2. **Use `AsSplitQuery()`** for multiple includes to avoid cartesian explosion
3. **Add indexes** on foreign key columns
4. **Lazy loading** should be avoided in production (use explicit eager loading)

## Checklist

- [ ] Updated entity classes with navigation properties
- [ ] Added foreign key properties where needed
- [ ] Configured relationships in entity configurations
- [ ] Chose appropriate delete behavior
- [ ] Added indexes for foreign keys
- [ ] Created and applied migration
- [ ] Updated repository methods to load related data
- [ ] Updated logic layer mappings
- [ ] Updated DTOs to include related data
- [ ] Tested CRUD operations with relationships

## Common Pitfalls

- Forgetting to add foreign key property in child entity
- Not configuring the relationship in entity configuration
- Circular references when serializing entities (use DTOs!)
- N+1 query problem (use Include or projections)
- Not choosing appropriate delete behavior
- Missing indexes on foreign keys
