# 10 — Validation & error handling

## 1. Ba tầng validate

| Tầng | Ví dụ |
|------|-------|
| Request (format) | `Name` bắt buộc, `Qty > 0`, email hợp lệ |
| Nghiệp vụ | “không đặt hàng khi shop đóng”, “stock đủ” |
| DB constraint | UNIQUE email, FK, CHECK |

Cả ba đều cần — DB là lưới an toàn cuối.

## 2. DataAnnotations (đủ cho case đơn giản)

```csharp
public sealed class CreateProductRequest
{
    [Required, StringLength(200, MinimumLength = 2)]
    public string Name { get; set; } = "";

    [Range(0.01, 1_000_000)]
    public decimal Price { get; set; }
}
```

Controller có `[ApiController]` → tự trả 400 `ValidationProblemDetails`.

## 3. FluentValidation (phức tạp hơn / minimal API)

```csharp
public sealed class CreateProductValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Price).GreaterThan(0);
        RuleFor(x => x.Sku).MustAsync(BeUniqueAsync).WithMessage("SKU đã tồn tại");
    }
}
```

```csharp
var result = await validator.ValidateAsync(req, ct);
if (!result.IsValid)
    return Results.ValidationProblem(result.ToDictionary());
```

## 4. ProblemDetails (RFC 7807) — chuẩn trả lỗi

```json
{
  "type": "https://httpstatuses.io/409",
  "title": "Out of stock",
  "status": 409,
  "detail": "Product 1a2b… còn 2, yêu cầu 5",
  "instance": "/api/orders",
  "traceId": "00-abc…"
}
```

```csharp
builder.Services.AddProblemDetails();
```

## 5. Global exception handler

```csharp
public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext ctx, Exception ex, CancellationToken ct)
    {
        var (status, title) = ex switch
        {
            NotFoundException            => (StatusCodes.Status404NotFound, "Not found"),
            OutOfStockException          => (StatusCodes.Status409Conflict, "Out of stock"),
            DbUpdateConcurrencyException => (StatusCodes.Status409Conflict, "Conflict"),
            UnauthorizedAccessException  => (StatusCodes.Status403Forbidden, "Forbidden"),
            _                            => (StatusCodes.Status500InternalServerError, "Server error")
        };

        if (status >= 500) logger.LogError(ex, "Unhandled");
        else logger.LogWarning(ex, "Handled {Title}", title);

        await Results.Problem(
            title: title,
            statusCode: status,
            detail: status >= 500 ? null : ex.Message   // không rò rỉ nội bộ khi 500
        ).ExecuteAsync(ctx);

        return true;
    }
}

builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();
```

## 6. Exception nghiệp vụ tự định nghĩa

```csharp
public sealed class NotFoundException(string what) : Exception($"{what} not found");
public sealed class OutOfStockException(Guid productId)
    : Exception($"Product {productId} out of stock");
```

Cách khác: **Result pattern** (không dùng exception cho case dự kiến được):

```csharp
public readonly record struct Result<T>(bool Ok, T? Value, string? Error);
```

Chọn 1 và nhất quán toàn project — PV hay hỏi lý do.

## 7. Điều không nên

- Trả 200 kèm `{ "success": false }` → client không xử lý được bằng status  
- Trả stack trace ra production  
- `catch` rồi `return null` (mất nguyên nhân)  
- Message lỗi lộ tên bảng/cột nội bộ  

---

## Checklist

- [ ] Validate request + nghiệp vụ + DB constraint  
- [ ] Trả `ProblemDetails` nhất quán  
- [ ] Global handler map exception → status  
- [ ] Không rò rỉ chi tiết nội bộ khi 500  

→ [11 — Auth JWT & authorization](../11-auth-jwt-authorization/theory.md)
