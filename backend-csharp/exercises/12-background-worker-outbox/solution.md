# Đáp án 12

```csharp
// trong place order, cùng SaveChanges / transaction:
db.Orders.Add(order);
db.OutboxMessages.Add(new OutboxMessage
{
    Id = Guid.NewGuid(),
    Type = "OrderPlaced",
    Payload = JsonSerializer.Serialize(new { order.Id, order.Total }),
    CreatedAt = DateTime.UtcNow
});
await db.SaveChangesAsync(ct);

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
                using var scope = scopeFactory.CreateScope();
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                var batch = await db.OutboxMessages
                    .Where(m => m.PublishedAt == null)
                    .OrderBy(m => m.CreatedAt)
                    .Take(50)
                    .ToListAsync(ct);

                foreach (var m in batch)
                {
                    logger.LogInformation("PUBLISH {Type} {Id}", m.Type, m.Id);
                    // await publisher.PublishAsync(...)
                    m.PublishedAt = DateTime.UtcNow;
                }
                if (batch.Count > 0) await db.SaveChangesAsync(ct);
            }
            catch (OperationCanceledException) { break; }
            catch (Exception ex) { logger.LogError(ex, "relay failed"); }

            await Task.Delay(TimeSpan.FromSeconds(2), ct);
        }
    }
}

builder.Services.AddHostedService<OutboxRelay>();
```

**Dual-write:** ghi DB rồi gọi queue/email riêng — một trong hai fail → mất/lệch event. Outbox = 1 TX.

**Không inject scoped DbContext vào HostedService:** service là singleton → captive dependency. Luôn `CreateScope()` mỗi vòng.
