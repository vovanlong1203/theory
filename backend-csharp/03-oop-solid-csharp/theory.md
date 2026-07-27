# 03 — OOP & SOLID trong C#

## 1. Interface = hợp đồng để DI + test

```csharp
public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body, CancellationToken ct = default);
}

public sealed class SmtpEmailSender : IEmailSender
{
    public Task SendAsync(string to, string subject, string body, CancellationToken ct = default)
        => Task.CompletedTask; // gọi SMTP thật
}
```

Service phụ thuộc `IEmailSender` → test thay bằng fake.

## 2. Constructor injection (chuẩn .NET)

```csharp
public sealed class OrderService(AppDbContext db, IEmailSender email, ILogger<OrderService> logger)
{
    public async Task<Guid> PlaceAsync(PlaceOrderCommand cmd, CancellationToken ct)
    {
        logger.LogInformation("Place order for {UserId}", cmd.UserId);
        // …
        return Guid.NewGuid();
    }
}
```

(`primary constructor` C# 12; cách cổ điển gán field `_db` cũng OK.)

## 3. SOLID — bản dùng được

| Chữ | Ý thực tế trong .NET |
|-----|----------------------|
| **S**RP | `OrderService` không tự render email HTML |
| **O**CP | Thêm `IPaymentProvider` mới, không sửa switch khổng lồ |
| **L**SP | Class con không throw `NotSupportedException` cho method cha |
| **I**SP | Interface nhỏ (`IEmailSender`) hơn `IUtilityService` 20 method |
| **D**IP | Service phụ thuộc interface, `Program.cs` quyết định implement |

## 4. abstract vs interface

- `interface`: hợp đồng, nhiều implement, không state.  
- `abstract class`: chia sẻ code chung + template method.

```csharp
public abstract class PaymentProvider
{
    public async Task<PaymentResult> PayAsync(decimal amount, CancellationToken ct)
    {
        Validate(amount);
        return await ChargeAsync(amount, ct);
    }
    protected virtual void Validate(decimal amount) { /* chung */ }
    protected abstract Task<PaymentResult> ChargeAsync(decimal amount, CancellationToken ct);
}
```

## 5. `sealed`, `static`, `readonly`

- `sealed` mặc định cho class không định kế thừa (rõ ý + nhanh hơn chút).  
- `static class` cho helper thuần (`public static class SlugHelper`).  
- `readonly` field / `init` property cho immutability.

## 6. Composition > inheritance

Kế thừa sâu 3–4 tầng là mùi. Ưu tiên: inject dependency, dùng interface nhỏ.

## 7. Anti-pattern hay gặp

| Mùi | Sửa |
|-----|-----|
| `Utils`/`Manager`/`Helper` khổng lồ | Tách theo nghiệp vụ |
| `IRepository<T>` generic bọc EF y hệt DbSet | Dùng DbContext trực tiếp trong service, hoặc repo có nghiệp vụ |
| Service `static` giữ state | Không test được, không thread-safe |
| Entity chứa logic HTTP | Domain không biết `HttpContext` |

---

## Checklist

- [ ] Viết interface + implement + inject qua constructor  
- [ ] Nói được SRP/DIP bằng ví dụ code mình  
- [ ] Biết khi nào abstract class  

→ [04 — Collections & LINQ](../04-collections-linq/theory.md)
