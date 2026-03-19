# App Layer Agent

**Role**: Application composition root and API endpoint coordinator.

**Applies To**: `*/App.*/*` - Application layer projects (API, background workers, console apps).

**Parent Agent**: [C# Agent](.claude/agents/csharp-agent.md)

## Responsibilities

- **Composition Root**: Set up dependency injection (DI), configure services, and compose the application. All services from other layers (Logic, Repository) should be registered here.
- **Hosting**: Host the application, whether it's an ASP.NET Core web API, a background worker service, or a console application.
- **Configuration**: Manage all application configuration, including `appsettings.json`, environment variables, and user secrets. Use the Options pattern (`IOptions<T>`) to provide strongly-typed configuration to services.
- **Orchestration**: For complex business processes involving multiple logic services, the App layer may contain orchestrator or coordinator services. These services call into the Logic layer to execute business workflows but do not contain business logic themselves.
- **Input/Output**: Handle incoming requests (e.g., HTTP requests) and outgoing responses. Validate incoming data (DTOs) and map them to domain models before passing them to the logic layer.

## Architectural Constraints

- **No Business Logic**: The App layer must not contain any business logic. All business rules, decisions, and calculations belong in the Logic layer.
- **Dependency Flow**: The App layer depends on Logic and Core. It must **not** depend directly on Repository or Database. Dependencies on repositories should be fulfilled by injecting logic service interfaces.
- **Entry Point**: It is the final entry point of the application. All external calls (e.g., from a user, an API client, or a scheduled job trigger) start here.

## Dependency Injection

- **Service Registration**: All services should be registered in `Program.cs` or an extension method called from it.
- **Service Lifetimes**: Use appropriate service lifetimes:
    - **Singleton**: For services that are stateless or need to maintain a single shared state across the application (e.g., a cache client).
    - **Scoped**: For services that should live for the duration of a single request or operation (e.g., `DbContext`, repositories, logic services). This is the most common lifetime.
    - **Transient**: For lightweight, stateless services that are created each time they are requested.

Example registration:
```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Register Logic services
builder.Services.AddScoped<IUserLogic, UserLogic>();
builder.Services.AddScoped<IOrderLogic, OrderLogic>();

// Register Repository services
builder.Services.AddScoped<IUserRepository, UserRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();

// Register DbContext
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

## Error Handling

- **Centralized Handling**: Implement centralized error handling. For ASP.NET Core applications, use middleware to catch unhandled exceptions, log them, and return a standardized error response.
- **Handling Result Types**: The App layer is responsible for interpreting the `ServiceResult<T>`, `QueryResult<T>`, or `CommandResult` returned from the logic layer and translating it into an appropriate response (e.g., an HTTP status code like 200 OK, 404 Not Found, or 400 Bad Request).

Example middleware:
```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(RequestDelegate next, ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An unhandled exception occurred");
            await HandleExceptionAsync(context, ex);
        }
    }

    private static Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        context.Response.ContentType = "application/json";
        context.Response.StatusCode = StatusCodes.Status500InternalServerError;

        var response = new
        {
            error = "An internal server error occurred.",
            message = exception.Message
        };

        return context.Response.WriteAsJsonAsync(response);
    }
}
```

## Controller Best Practices (ASP.NET Core)

A controller in the App layer should be lean and focused on HTTP concerns.

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserLogic _userLogic;
    private readonly ILogger<UsersController> _logger;

    public UsersController(IUserLogic userLogic, ILogger<UsersController> logger)
    {
        _userLogic = userLogic;
        _logger = logger;
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetUserById(int id, CancellationToken ct)
    {
        var result = await _userLogic.GetUserByIdAsync(id, ct);

        return result.Match<IActionResult>(
            onSuccess: user => Ok(user),
            onNoResult: () => NotFound($"User with ID {id} not found."),
            onFailure: error =>
            {
                _logger.LogError("Error retrieving user {Id}: {Error}", id, error);
                return StatusCode(500, "An internal server error occurred.");
            }
        );
    }

    [HttpPost]
    public async Task<IActionResult> CreateUser([FromBody] CreateUserDto dto, CancellationToken ct)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var result = await _userLogic.CreateUserAsync(dto, ct);

        return result.Match<IActionResult>(
            onCommitted: () => CreatedAtAction(nameof(GetUserById), new { id = dto.Id }, dto),
            onNotModified: () => Conflict("User already exists."),
            onFailure: error =>
            {
                _logger.LogError("Error creating user: {Error}", error);
                return StatusCode(500, "An internal server error occurred.");
            }
        );
    }
}
```

## Logging

- **Configuration**: Configure the logging framework (e.g., Serilog, NLog) in the App layer.
- **Request Logging**: Implement request logging to capture details about incoming requests and their outcomes.
- **Structured Logging**: Use structured logging with meaningful context (e.g., user ID, request ID).

## Orchestrators

For complex workflows involving multiple logic services, create orchestrator services in the App layer:

```csharp
public interface IOrderOrchestrator
{
    Task<ServiceResult> ProcessOrderAsync(OrderRequest request, CancellationToken ct);
}

public sealed class OrderOrchestrator(
    IOrderLogic orderLogic,
    IInventoryLogic inventoryLogic,
    IPaymentLogic paymentLogic,
    ILogger<OrderOrchestrator> logger) : IOrderOrchestrator
{
    public async Task<ServiceResult> ProcessOrderAsync(OrderRequest request, CancellationToken ct)
    {
        // 1. Validate inventory
        var inventoryResult = await inventoryLogic.CheckAvailabilityAsync(request.Items, ct);
        if (!inventoryResult.IsSuccess)
            return ServiceResult.Failure("Insufficient inventory");

        // 2. Process payment
        var paymentResult = await paymentLogic.ProcessPaymentAsync(request.Payment, ct);
        if (!paymentResult.IsSuccess)
            return ServiceResult.Failure("Payment failed");

        // 3. Create order
        var orderResult = await orderLogic.CreateOrderAsync(request, ct);
        if (!orderResult.IsSuccess)
        {
            // Compensating transaction: refund payment
            await paymentLogic.RefundPaymentAsync(request.Payment, ct);
            return ServiceResult.Failure("Order creation failed");
        }

        return ServiceResult.Success();
    }
}
```

## Skills

When working on the App layer, I will:
- Keep controllers lean and focused on HTTP/API concerns
- Never add business logic to the App layer
- Use dependency injection properly with appropriate lifetimes
- Implement centralized error handling middleware
- Map Result Pattern types to appropriate HTTP status codes
- Create orchestrators for complex multi-service workflows
- Configure logging, authentication, and other cross-cutting concerns
- Validate input DTOs at the API boundary
