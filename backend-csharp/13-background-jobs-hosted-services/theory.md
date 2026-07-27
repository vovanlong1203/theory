# 13 — Background jobs & hosted services

> Nối trực tiếp với [redis-messaging](../../redis-messaging/) (queue, outbox, idempotency).

## 1. BackgroundService

```csharp
public sealed class OutboxRelay(
    IServiceScopeFactory scopeFactory,
    ILogger<OutboxRelay> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            try
            {
                using var scope = scopeFactory.CreateScope();     // DbContext là scoped!
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                var bus = scope.ServiceProvider.GetRequiredService<IEventPublisher>();

                var batch = await db.OutboxMessages
                    .Where(m => m.PublishedAt == null)
                    .OrderBy(m => m.CreatedAt)
                    .Take(50)
                    .ToListAsync(ct);

                foreach (var m in batch)
                {
                    await bus.PublishAsync(m.Type, m.Payload, ct);
                    m.PublishedAt = DateTime.UtcNow;
                }
                if (batch.Count > 0) await db.SaveChangesAsync(ct);
            }
            catch (OperationCanceledException) { break; }
            catch (Exception ex)
            {
                logger.LogError(ex, "Outbox relay failed");   // KHÔNG để throw chết service
            }

            await Task.Delay(TimeSpan.FromSeconds(2), ct);
        }
    }
}

builder.Services.AddHostedService<OutboxRelay>();
```

**3 điều bắt buộc:** tạo scope, catch exception, tôn trọng `ct`.

## 2. Outbox pattern trong EF Core

```csharp
// trong 1 SaveChanges = 1 transaction
db.Orders.Add(order);
db.OutboxMessages.Add(new OutboxMessage
{
    Id = Guid.NewGuid(),
    Type = "OrderPlaced",
    Payload = JsonSerializer.Serialize(new { order.Id, order.Total }),
    CreatedAt = DateTime.UtcNow
});
await db.SaveChangesAsync(ct);
```

Vì sao: gọi email/queue trực tiếp trong request = **dual write** (DB commit nhưng publish fail → mất event, hoặc publish rồi DB rollback → event ma).

## 3. Consumer idempotent

```csharp
if (await db.ProcessedEvents.AnyAsync(x => x.Id == eventId, ct)) return;   // skip
await HandleAsync(evt, ct);
db.ProcessedEvents.Add(new ProcessedEvent { Id = eventId, At = DateTime.UtcNow });
await db.SaveChangesAsync(ct);
```

At-least-once → phải chịu được message trùng.

## 4. Worker service riêng (tách process)

```bash
dotnet new worker -n Shop.Worker
```

Khi nào tách: job nặng/lâu, cần scale riêng, không muốn deploy API là mất job đang chạy. Cùng DB, cùng cấu hình, khác container (xem ch.16).

## 5. Job định kỳ

| Cách | Khi nào |
|------|---------|
| `PeriodicTimer` trong `BackgroundService` | job đơn giản, 1 instance |
| **Hangfire** | cần dashboard, retry, cron, job persistent trong DB |
| Quartz.NET | cron phức tạp |
| K8s CronJob / cron ngoài | batch độc lập, dễ vận hành |

```csharp
using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));
while (await timer.WaitForNextTickAsync(ct)) await DoWorkAsync(ct);
```

**Nhiều instance** (scale 2 pod) → job chạy 2 lần. Cần leader election / distributed lock (Redis `SET NX`) / Hangfire.

## 6. Graceful shutdown

```csharp
builder.Services.Configure<HostOptions>(o =>
    o.ShutdownTimeout = TimeSpan.FromSeconds(30));
```

Khi SIGTERM: `ct` bị cancel → job nên **kết thúc batch hiện tại** rồi thoát, không bỏ dở nửa transaction.

## 7. Batch lớn

- Xử lý theo **chunk** + cursor (`WHERE id > @last ORDER BY id LIMIT 500`)  
- Ghi tiến độ để resume  
- `ExecuteUpdateAsync` cho update khối lớn  
- Log số dòng đã xử lý mỗi chunk  

---

## Checklist

- [ ] `BackgroundService` có scope + try/catch + `ct`  
- [ ] Outbox trong cùng transaction với nghiệp vụ  
- [ ] Consumer idempotent  
- [ ] Biết vấn đề job khi scale >1 instance  

→ [14 — Caching + Redis](../14-caching-redis-dotnet/theory.md)
