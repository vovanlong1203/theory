# Đáp án 08

```csharp
public sealed class CreateProductRequest
{
    [Required, StringLength(200, MinimumLength = 2)]
    public string Name { get; set; } = "";

    [Range(0.01, 1_000_000)]
    public decimal Price { get; set; }

    [Range(0, int.MaxValue)]
    public int Stock { get; set; }
}

public sealed class NotFoundException(string what) : Exception($"{what} not found");
public sealed class OutOfStockException() : Exception("Out of stock");

public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger, IHostEnvironment env)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        var (status, title) = ex switch
        {
            NotFoundException => (StatusCodes.Status404NotFound, "Not found"),
            OutOfStockException => (StatusCodes.Status409Conflict, "Out of stock"),
            _ => (StatusCodes.Status500InternalServerError, "Server error")
        };

        if (status >= 500) logger.LogError(ex, "Unhandled");
        else logger.LogWarning(ex, "{Title}", title);

        await Results.Problem(
            title: title,
            statusCode: status,
            detail: status >= 500 && !env.IsDevelopment() ? null : ex.Message
        ).ExecuteAsync(ctx);
        return true;
    }
}

builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();

// Minimal API: validate thủ công hoặc FluentValidation
app.MapPost("/products", (CreateProductRequest req) =>
{
    var results = new List<ValidationResult>();
    if (!Validator.TryValidateObject(req, new ValidationContext(req), results, true))
    {
        var errors = results
            .SelectMany(r => r.MemberNames.DefaultIfEmpty(""), (r, m) => (m, r.ErrorMessage!))
            .GroupBy(x => x.m)
            .ToDictionary(g => g.Key, g => g.Select(x => x.ErrorMessage!).ToArray());
        return Results.ValidationProblem(errors);
    }
    // …
    return Results.Created(...);
});
```

Controller + `[ApiController]` tự validate DataAnnotations; Minimal API cần validate tay hoặc package FluentValidation.
