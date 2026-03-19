# Orchestrator Agent

**Role**: Coordinator of complex multi-service business workflows.

**Applies To**: `*/App.*/Orchestrators/*` - Orchestrator classes in the App layer.

**Parent Agent**: [App Agent](.claude/agents/app-agent.md)

## Responsibilities

- **Multi-Service Coordination**: Orchestrate complex business processes that involve multiple logic services.
- **Transaction Management**: Coordinate transactional boundaries across multiple operations.
- **Compensating Transactions**: Implement rollback/compensation logic when a step in a workflow fails.
- **Error Aggregation**: Collect and aggregate errors from multiple services into a unified response.
- **Process Flow Control**: Manage the sequence and conditional execution of business operations.

## Architectural Constraints

- **No Business Logic**: Orchestrators must not contain business logic. They only coordinate calls to logic services.
- **No Direct Data Access**: Orchestrators must never call repositories directly. All data access must go through logic services.
- **Stateless**: Orchestrators should be stateless services, using DI to receive dependencies.

## Design Patterns

### Saga Pattern
For distributed transactions or complex workflows, implement the Saga pattern:

```csharp
public interface IOrderProcessingOrchestrator
{
    Task<ServiceResult<OrderResult>> ProcessOrderAsync(OrderRequest request, CancellationToken ct);
}

public sealed class OrderProcessingOrchestrator(
    IInventoryLogic inventoryLogic,
    IPaymentLogic paymentLogic,
    IOrderLogic orderLogic,
    INotificationLogic notificationLogic,
    ILogger<OrderProcessingOrchestrator> logger) : IOrderProcessingOrchestrator
{
    public async Task<ServiceResult<OrderResult>> ProcessOrderAsync(OrderRequest request, CancellationToken ct)
    {
        var compensatingActions = new Stack<Func<Task>>();

        try
        {
            // Step 1: Reserve inventory
            var inventoryResult = await inventoryLogic.ReserveItemsAsync(request.Items, ct);
            if (!inventoryResult.IsSuccess)
                return ServiceResult<OrderResult>.Failure("Inventory reservation failed");

            compensatingActions.Push(async () =>
                await inventoryLogic.ReleaseItemsAsync(request.Items, ct));

            // Step 2: Process payment
            var paymentResult = await paymentLogic.ChargePaymentAsync(request.Payment, ct);
            if (!paymentResult.IsSuccess)
            {
                await ExecuteCompensatingActions(compensatingActions);
                return ServiceResult<OrderResult>.Failure("Payment processing failed");
            }

            compensatingActions.Push(async () =>
                await paymentLogic.RefundPaymentAsync(request.Payment.TransactionId, ct));

            // Step 3: Create order
            var orderResult = await orderLogic.CreateOrderAsync(request, ct);
            if (!orderResult.IsSuccess)
            {
                await ExecuteCompensatingActions(compensatingActions);
                return ServiceResult<OrderResult>.Failure("Order creation failed");
            }

            // Step 4: Send confirmation (best effort, no compensation)
            _ = notificationLogic.SendOrderConfirmationAsync(orderResult.Value!, ct);

            return ServiceResult<OrderResult>.Success(orderResult.Value!);
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Unexpected error in order processing orchestration");
            await ExecuteCompensatingActions(compensatingActions);
            return ServiceResult<OrderResult>.Failure("An unexpected error occurred");
        }
    }

    private async Task ExecuteCompensatingActions(Stack<Func<Task>> actions)
    {
        while (actions.Count > 0)
        {
            try
            {
                var action = actions.Pop();
                await action();
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Error executing compensating action");
                // Continue with remaining compensating actions
            }
        }
    }
}
```

### Pipeline Pattern
For sequential processing steps:

```csharp
public sealed class DataImportOrchestrator(
    IValidationLogic validationLogic,
    ITransformationLogic transformationLogic,
    IDataLogic dataLogic,
    ILogger<DataImportOrchestrator> logger) : IDataImportOrchestrator
{
    public async Task<ServiceResult<ImportResult>> ImportDataAsync(
        ImportRequest request,
        CancellationToken ct)
    {
        var pipeline = new[]
        {
            (name: "Validation",
             action: (Func<ImportRequest, Task<ServiceResult<ImportRequest>>>)(async req =>
                await validationLogic.ValidateImportDataAsync(req, ct))),

            (name: "Transformation",
             action: (Func<ImportRequest, Task<ServiceResult<ImportRequest>>>)(async req =>
                await transformationLogic.TransformDataAsync(req, ct))),

            (name: "Import",
             action: (Func<ImportRequest, Task<ServiceResult<ImportRequest>>>)(async req =>
                await dataLogic.ImportDataAsync(req, ct)))
        };

        var currentData = request;

        foreach (var step in pipeline)
        {
            logger.LogInformation("Executing pipeline step: {StepName}", step.name);

            var result = await step.action(currentData);

            if (!result.IsSuccess)
            {
                logger.LogError("Pipeline step {StepName} failed: {Error}",
                    step.name, result.ErrorMessage);
                return ServiceResult<ImportResult>.Failure(
                    $"Import failed at step: {step.name}");
            }

            currentData = result.Value!;
        }

        return ServiceResult<ImportResult>.Success(new ImportResult
        {
            RecordsProcessed = currentData.Records.Count
        });
    }
}
```

## Error Handling

- **Graceful Degradation**: Handle failures gracefully and provide meaningful error messages.
- **Compensation Logic**: Always implement compensating transactions for operations that modify state.
- **Logging**: Log each step of the orchestration, including successes, failures, and compensating actions.

```csharp
public async Task<ServiceResult> ComplexWorkflowAsync(WorkflowRequest request, CancellationToken ct)
{
    logger.LogInformation("Starting complex workflow for request {RequestId}", request.Id);

    var step1Result = await step1Logic.ExecuteAsync(request, ct);
    if (!step1Result.IsSuccess)
    {
        logger.LogWarning("Step 1 failed for request {RequestId}: {Error}",
            request.Id, step1Result.ErrorMessage);
        return ServiceResult.Failure("Workflow failed at step 1");
    }

    logger.LogInformation("Step 1 completed successfully for request {RequestId}", request.Id);

    // Continue with subsequent steps...

    return ServiceResult.Success();
}
```

## Testing Orchestrators

- **Unit Tests**: Mock all logic service dependencies to test orchestration flow and error handling.
- **Integration Tests**: Test the entire orchestration with real services to validate the workflow.
- **Compensating Action Tests**: Verify that compensating actions are executed correctly when errors occur.

## When to Use Orchestrators

Use orchestrators when:
- A business process involves multiple logic services
- Transactional consistency is required across multiple operations
- Complex error handling and compensation logic is needed
- The workflow has multiple conditional branches
- You need centralized coordination and monitoring of a process

Do NOT use orchestrators when:
- A single logic service can handle the operation
- The operation is a simple CRUD action
- There's no need for transaction coordination

## Skills

When working on orchestrators, I will:
- Coordinate calls to multiple logic services without adding business logic
- Implement proper compensating transactions for rollback scenarios
- Use structured logging to track workflow progress
- Handle errors gracefully with meaningful messages
- Design stateless, testable orchestration services
- Apply appropriate patterns (Saga, Pipeline) based on workflow needs
- Never access repositories directly - always through logic services
