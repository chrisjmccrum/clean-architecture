# Skill: Implement Caching with Decorator Pattern

This skill guides you through adding caching to repositories using the Decorator Pattern to improve performance without modifying the original repository code.

## When to Use Caching

Use caching for:
- Frequently accessed, rarely changed data (e.g., lookup tables, reference data)
- Expensive database queries or computations
- Data that can tolerate some staleness

Don't cache:
- Data that changes frequently
- User-specific sensitive data
- Real-time data requirements

## Caching Strategies

1. **In-Memory Cache**: Fast, but lost on application restart (use `IMemoryCache`)
2. **Distributed Cache**: Shared across instances (use `IDistributedCache` with Redis)
3. **Hybrid**: In-memory with distributed cache fallback

## Step-by-Step Process

### 1. Choose Cache Provider

#### Option A: In-Memory Cache (Simple, Single Instance)

**Register in DI** (`Program.cs`):
```csharp
builder.Services.AddMemoryCache();
```

#### Option B: Distributed Cache (Redis, Multiple Instances)

**Install package**:
```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

**Register in DI**:
```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "AppCache";
});
```

### 2. Create Cache Interface (Optional but Recommended)

**File**: `[Project].Core/Caching/ICacheService.cs`

```csharp
public interface ICacheService
{
    Task<T?> GetAsync<T>(string key, CancellationToken ct = default);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null, CancellationToken ct = default);
    Task RemoveAsync(string key, CancellationToken ct = default);
    Task RemoveByPrefixAsync(string prefix, CancellationToken ct = default);
}
```

### 3. Implement Cache Service

**File**: `[Project].Infrastructure/Caching/CacheService.cs`

#### In-Memory Implementation:
```csharp
public sealed class MemoryCacheService(IMemoryCache cache) : ICacheService
{
    private static readonly ConcurrentDictionary<string, byte> _keys = new();

    public Task<T?> GetAsync<T>(string key, CancellationToken ct = default)
    {
        cache.TryGetValue(key, out T? value);
        return Task.FromResult(value);
    }

    public Task SetAsync<T>(string key, T value, TimeSpan? expiration = null, CancellationToken ct = default)
    {
        var options = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = expiration ?? TimeSpan.FromMinutes(10)
        };

        cache.Set(key, value, options);
        _keys.TryAdd(key, 0);

        return Task.CompletedTask;
    }

    public Task RemoveAsync(string key, CancellationToken ct = default)
    {
        cache.Remove(key);
        _keys.TryRemove(key, out _);
        return Task.CompletedTask;
    }

    public Task RemoveByPrefixAsync(string prefix, CancellationToken ct = default)
    {
        var keysToRemove = _keys.Keys.Where(k => k.StartsWith(prefix)).ToList();
        foreach (var key in keysToRemove)
        {
            cache.Remove(key);
            _keys.TryRemove(key, out _);
        }
        return Task.CompletedTask;
    }
}
```

#### Distributed Cache Implementation:
```csharp
public sealed class DistributedCacheService(
    IDistributedCache cache,
    ILogger<DistributedCacheService> logger) : ICacheService
{
    private static readonly JsonSerializerOptions _jsonOptions = new()
    {
        PropertyNameCaseInsensitive = true
    };

    public async Task<T?> GetAsync<T>(string key, CancellationToken ct = default)
    {
        try
        {
            var data = await cache.GetStringAsync(key, ct);
            return data is null ? default : JsonSerializer.Deserialize<T>(data, _jsonOptions);
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Error getting cached value for key {Key}", key);
            return default;
        }
    }

    public async Task SetAsync<T>(string key, T value, TimeSpan? expiration = null, CancellationToken ct = default)
    {
        try
        {
            var options = new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = expiration ?? TimeSpan.FromMinutes(10)
            };

            var data = JsonSerializer.Serialize(value, _jsonOptions);
            await cache.SetStringAsync(key, data, options, ct);
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Error setting cached value for key {Key}", key);
        }
    }

    public async Task RemoveAsync(string key, CancellationToken ct = default)
    {
        try
        {
            await cache.RemoveAsync(key, ct);
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Error removing cached value for key {Key}", key);
        }
    }

    public Task RemoveByPrefixAsync(string prefix, CancellationToken ct = default)
    {
        // Note: Distributed cache doesn't support prefix removal easily
        // Consider using Redis features directly or maintaining a set of keys
        logger.LogWarning("RemoveByPrefix not fully supported with distributed cache");
        return Task.CompletedTask;
    }
}
```

### 4. Register Cache Service

**File**: `Program.cs`

```csharp
// Choose one based on your needs
builder.Services.AddMemoryCache();
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();

// OR for distributed cache
builder.Services.AddStackExchangeRedisCache(options => { /* ... */ });
builder.Services.AddSingleton<ICacheService, DistributedCacheService>();
```

### 5. Create Cached Repository Decorator

**File**: `[Project].Repository/[Domain]/Cached[Entity]Repository.cs`

```csharp
public sealed class CachedUserRepository(
    UserRepository innerRepository,
    ICacheService cache,
    ILogger<CachedUserRepository> logger) : IUserRepository
{
    private static readonly TimeSpan DefaultCacheDuration = TimeSpan.FromMinutes(5);
    private const string CacheKeyPrefix = "user";

    // Helper methods for cache keys
    private static string GetCacheKey(int id) => $"{CacheKeyPrefix}:{id}";
    private static string GetCacheKey(string email) => $"{CacheKeyPrefix}:email:{email}";
    private static string GetAllCacheKey() => $"{CacheKeyPrefix}:all";

    // Read methods - check cache first
    public async ValueTask<QueryResult<UserEntity>> GetByIdAsync(int id, CancellationToken ct)
    {
        var cacheKey = GetCacheKey(id);

        // Try to get from cache
        var cached = await cache.GetAsync<UserEntity>(cacheKey, ct);
        if (cached is not null)
        {
            logger.LogDebug("Cache hit for user {Id}", id);
            return QueryResult<UserEntity>.Success(cached);
        }

        // Cache miss - get from repository
        logger.LogDebug("Cache miss for user {Id}", id);
        var result = await innerRepository.GetByIdAsync(id, ct);

        // Cache successful results
        if (result.IsSuccess && result.Value is not null)
        {
            await cache.SetAsync(cacheKey, result.Value, DefaultCacheDuration, ct);
        }

        return result;
    }

    public async ValueTask<QueryResult<UserEntity>> GetByEmailAsync(string email, CancellationToken ct)
    {
        var cacheKey = GetCacheKey(email);

        var cached = await cache.GetAsync<UserEntity>(cacheKey, ct);
        if (cached is not null)
        {
            logger.LogDebug("Cache hit for user email {Email}", email);
            return QueryResult<UserEntity>.Success(cached);
        }

        logger.LogDebug("Cache miss for user email {Email}", email);
        var result = await innerRepository.GetByEmailAsync(email, ct);

        if (result.IsSuccess && result.Value is not null)
        {
            await cache.SetAsync(cacheKey, result.Value, DefaultCacheDuration, ct);
            // Also cache by ID
            await cache.SetAsync(GetCacheKey(result.Value.Id), result.Value, DefaultCacheDuration, ct);
        }

        return result;
    }

    public async ValueTask<QueryResult<List<UserEntity>>> GetAllAsync(CancellationToken ct)
    {
        var cacheKey = GetAllCacheKey();

        var cached = await cache.GetAsync<List<UserEntity>>(cacheKey, ct);
        if (cached is not null)
        {
            logger.LogDebug("Cache hit for all users");
            return QueryResult<List<UserEntity>>.Success(cached);
        }

        logger.LogDebug("Cache miss for all users");
        var result = await innerRepository.GetAllAsync(ct);

        if (result.IsSuccess && result.Value is not null)
        {
            await cache.SetAsync(cacheKey, result.Value, DefaultCacheDuration, ct);
        }

        return result;
    }

    // Write methods - invalidate cache
    public async Task<CommandResult> InsertAsync(UserEntity entity, CancellationToken ct)
    {
        var result = await innerRepository.InsertAsync(entity, ct);

        if (result.IsCommitted)
        {
            // Invalidate relevant caches
            await cache.RemoveAsync(GetAllCacheKey(), ct);
            if (!string.IsNullOrEmpty(entity.Email))
            {
                await cache.RemoveAsync(GetCacheKey(entity.Email), ct);
            }

            logger.LogDebug("Invalidated cache after inserting user");
        }

        return result;
    }

    public async Task<CommandResult> UpdateAsync(UserEntity entity, CancellationToken ct)
    {
        var result = await innerRepository.UpdateAsync(entity, ct);

        if (result.IsCommitted)
        {
            // Invalidate all related cache entries
            await cache.RemoveAsync(GetCacheKey(entity.Id), ct);
            await cache.RemoveAsync(GetAllCacheKey(), ct);
            if (!string.IsNullOrEmpty(entity.Email))
            {
                await cache.RemoveAsync(GetCacheKey(entity.Email), ct);
            }

            logger.LogDebug("Invalidated cache for user {Id}", entity.Id);
        }

        return result;
    }

    public async Task<CommandResult> DeleteAsync(int id, CancellationToken ct)
    {
        var result = await innerRepository.DeleteAsync(id, ct);

        if (result.IsCommitted)
        {
            // Invalidate caches
            await cache.RemoveAsync(GetCacheKey(id), ct);
            await cache.RemoveAsync(GetAllCacheKey(), ct);
            // Note: Can't easily invalidate email cache without knowing the email

            logger.LogDebug("Invalidated cache for deleted user {Id}", id);
        }

        return result;
    }
}
```

### 6. Register Cached Repository

**File**: `Program.cs` or service registration extension

```csharp
// Register the concrete repository
builder.Services.AddScoped<UserRepository>();

// Register the cached decorator
builder.Services.AddScoped<IUserRepository>(provider =>
    new CachedUserRepository(
        provider.GetRequiredService<UserRepository>(),
        provider.GetRequiredService<ICacheService>(),
        provider.GetRequiredService<ILogger<CachedUserRepository>>()
    ));
```

## Advanced Patterns

### Cache-Aside Pattern with Refresh

```csharp
public async ValueTask<QueryResult<UserEntity>> GetByIdAsync(int id, CancellationToken ct)
{
    var cacheKey = GetCacheKey(id);

    // Try cache first
    var cached = await cache.GetAsync<CacheEntry<UserEntity>>(cacheKey, ct);
    if (cached is not null)
    {
        // Check if needs refresh (soft expiration)
        if (cached.CreatedAt.AddMinutes(4) > DateTime.UtcNow)
        {
            logger.LogDebug("Cache hit for user {Id}", id);
            return QueryResult<UserEntity>.Success(cached.Value);
        }

        // Trigger async refresh but return cached value
        _ = Task.Run(async () =>
        {
            var fresh = await innerRepository.GetByIdAsync(id, ct);
            if (fresh.IsSuccess)
            {
                await cache.SetAsync(cacheKey, new CacheEntry<UserEntity>
                {
                    Value = fresh.Value!,
                    CreatedAt = DateTime.UtcNow
                }, DefaultCacheDuration, ct);
            }
        }, ct);

        return QueryResult<UserEntity>.Success(cached.Value);
    }

    // Cache miss
    var result = await innerRepository.GetByIdAsync(id, ct);
    if (result.IsSuccess && result.Value is not null)
    {
        await cache.SetAsync(cacheKey, new CacheEntry<UserEntity>
        {
            Value = result.Value,
            CreatedAt = DateTime.UtcNow
        }, DefaultCacheDuration, ct);
    }

    return result;
}

private record CacheEntry<T>
{
    public required T Value { get; init; }
    public DateTime CreatedAt { get; init; }
}
```

### Cache Warming

```csharp
public sealed class CacheWarmupService(
    IUserRepository userRepository,
    ICacheService cache,
    ILogger<CacheWarmupService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken); // Wait for app to start

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                logger.LogInformation("Starting cache warmup");

                // Warm up frequently accessed data
                var users = await userRepository.GetAllAsync(stoppingToken);
                // Cache is already populated by the decorated repository

                logger.LogInformation("Cache warmup completed");
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Error during cache warmup");
            }

            await Task.Delay(TimeSpan.FromHours(1), stoppingToken);
        }
    }
}
```

## Testing Cached Repositories

```csharp
public class CachedUserRepositoryTests
{
    private readonly Mock<UserRepository> _mockInnerRepository;
    private readonly Mock<ICacheService> _mockCache;
    private readonly Mock<ILogger<CachedUserRepository>> _mockLogger;
    private readonly CachedUserRepository _cachedRepository;

    public CachedUserRepositoryTests()
    {
        _mockInnerRepository = new Mock<UserRepository>();
        _mockCache = new Mock<ICacheService>();
        _mockLogger = new Mock<ILogger<CachedUserRepository>>();
        _cachedRepository = new CachedUserRepository(
            _mockInnerRepository.Object,
            _mockCache.Object,
            _mockLogger.Object);
    }

    [Fact]
    public async Task GetByIdAsync_CacheHit_ReturnsFromCache()
    {
        // Arrange
        var user = new UserEntity { Id = 1, Name = "John" };
        _mockCache.Setup(c => c.GetAsync<UserEntity>(It.IsAny<string>(), default))
            .ReturnsAsync(user);

        // Act
        var result = await _cachedRepository.GetByIdAsync(1, default);

        // Assert
        Assert.True(result.IsSuccess);
        Assert.Equal(user, result.Value);
        _mockInnerRepository.Verify(r => r.GetByIdAsync(It.IsAny<int>(), default), Times.Never);
    }

    [Fact]
    public async Task GetByIdAsync_CacheMiss_FetchesFromRepository()
    {
        // Arrange
        var user = new UserEntity { Id = 1, Name = "John" };
        _mockCache.Setup(c => c.GetAsync<UserEntity>(It.IsAny<string>(), default))
            .ReturnsAsync((UserEntity?)null);
        _mockInnerRepository.Setup(r => r.GetByIdAsync(1, default))
            .ReturnsAsync(QueryResult<UserEntity>.Success(user));

        // Act
        var result = await _cachedRepository.GetByIdAsync(1, default);

        // Assert
        Assert.True(result.IsSuccess);
        _mockCache.Verify(c => c.SetAsync(It.IsAny<string>(), user, It.IsAny<TimeSpan>(), default), Times.Once);
    }
}
```

## Checklist

- [ ] Chose appropriate cache provider (in-memory vs distributed)
- [ ] Created cache service interface and implementation
- [ ] Registered cache service in DI
- [ ] Created cached repository decorator
- [ ] Implemented cache-on-read logic
- [ ] Implemented cache invalidation on write
- [ ] Used appropriate cache keys with prefixes
- [ ] Set reasonable cache expiration times
- [ ] Registered cached repository decorator in DI
- [ ] Added logging for cache hits/misses
- [ ] Tested cache behavior

## Common Pitfalls

- Caching data that changes too frequently
- Not invalidating cache on updates/deletes
- Cache keys that collide between different entities
- Not handling cache failures gracefully
- Over-caching and consuming too much memory
- Forgetting to register the decorator in DI
- Not monitoring cache hit/miss ratios
