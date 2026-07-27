# 07 — DI · Middleware · Config · Logging

## 1. DI lifetime (câu hỏi PV kinh điển)

| Lifetime | Sống bao lâu | Dùng cho |
|----------|--------------|----------|
| `AddSingleton` | cả app | cache in-memory, config đã parse, HTTP client factory policy |
| `AddScoped` | 1 request | `DbContext`, service nghiệp vụ |
| `AddTransient` | mỗi lần resolve | object nhẹ, không state |

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>();
```

**Bẫy captive dependency:** singleton inject scoped (`DbContext`) → context bị giữ mãi, lỗi/dữ liệu bẩn. Trong singleton/`BackgroundService`, tạo scope:

```csharp
using var scope = _scopeFactory.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

## 2. Middleware pipeline

```csharp
app.UseExceptionHandler();     // sớm nhất (bắt lỗi tầng dưới)
app.UseHttpsRedirection();
app.UseCors();
app.UseAuthentication();       // trước Authorization
app.UseAuthorization();
app.MapControllers();
```

Thứ tự **quan trọng**: middleware đăng ký trước chạy trước (và chạy lại theo chiều ngược khi response đi ra).

Middleware tự viết:

```csharp
app.Use(async (ctx, next) =>
{
    var sw = Stopwatch.StartNew();
    await next(ctx);
    logger.LogInformation("{Method} {Path} → {Status} in {Ms}ms",
        ctx.Request.Method, ctx.Request.Path, ctx.Response.StatusCode, sw.ElapsedMilliseconds);
});
```

## 3. Configuration

Thứ tự override (sau thắng trước): `appsettings.json` → `appsettings.{Environment}.json` → user secrets (dev) → **biến môi trường** → CLI args.

```json
{
  "ConnectionStrings": { "Default": "Host=db;Database=shop;Username=app;Password=pass" },
  "Jwt": { "Issuer": "shop", "Audience": "shop-api", "ExpiresMinutes": 60 }
}
```

Env var lồng nhau dùng `__`: `Jwt__Issuer=shop`, `ConnectionStrings__Default=…` (khớp Docker Compose).

## 4. Options pattern

```csharp
public sealed class JwtOptions
{
    public required string Issuer { get; init; }
    public required string Audience { get; init; }
    public int ExpiresMinutes { get; init; } = 60;
}

builder.Services.AddOptions<JwtOptions>()
    .Bind(builder.Configuration.GetSection("Jwt"))
    .ValidateDataAnnotations()
    .ValidateOnStart();          // fail fast khi thiếu config

// dùng
public sealed class TokenService(IOptions<JwtOptions> options) { … }
```

Secret: **không** commit. Dev: `dotnet user-secrets set "Jwt:Key" "…"`. Prod: env var / secret manager.

## 5. Logging

```csharp
logger.LogInformation("Order {OrderId} placed by {UserId}", order.Id, userId);
```

- **Structured logging**: dùng placeholder, không `$"…{id}"` (mất field khi query log).  
- Level: Trace/Debug (dev) · Information (nghiệp vụ) · Warning (bất thường xử lý được) · Error (thất bại) · Critical.  
- Không log mật khẩu / token / thẻ / PII.  
- Serilog phổ biến khi cần sink (file, Seq, ELK).

## 6. Health check

```csharp
builder.Services.AddHealthChecks().AddDbContextCheck<AppDbContext>();
app.MapHealthChecks("/health");
```

Dùng cho Docker `healthcheck` và K8s probes (xem [devops](../../devops/)).

---

## Checklist

- [ ] Giải thích 3 lifetime + captive dependency  
- [ ] Viết 1 middleware log request  
- [ ] Bind + validate options  
- [ ] Structured logging, không log secret  

→ [08 — EF Core basics](../08-efcore-basics/theory.md)
