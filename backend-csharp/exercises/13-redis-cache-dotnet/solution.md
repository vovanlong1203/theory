# Đáp án 13

```csharp
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis");
    o.InstanceName = "shop:";
});

app.MapGet("/products/{id:guid}", async (
    Guid id, AppDbContext db, IDistributedCache cache, ILogger<Program> log, CancellationToken ct) =>
{
    var key = $"product:{id}";
    var cached = await cache.GetStringAsync(key, ct);
    if (cached is not null)
    {
        log.LogInformation("CACHE HIT {Key}", key);
        return Results.Ok(JsonSerializer.Deserialize<ProductDto>(cached));
    }

    log.LogInformation("CACHE MISS {Key}", key);
    var dto = await db.Products.AsNoTracking()
        .Where(p => p.Id == id)
        .Select(p => new ProductDto(p.Id, p.Name, p.Price))
        .FirstOrDefaultAsync(ct);
    if (dto is null) return Results.NotFound();

    await cache.SetStringAsync(key, JsonSerializer.Serialize(dto),
        new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(60) },
        ct);
    return Results.Ok(dto);
});

app.MapPut("/products/{id:guid}", async (Guid id, UpdateProductRequest req,
    AppDbContext db, IDistributedCache cache, CancellationToken ct) =>
{
    var n = await db.Products.Where(p => p.Id == id)
        .ExecuteUpdateAsync(s => s
            .SetProperty(p => p.Name, req.Name)
            .SetProperty(p => p.Price, req.Price), ct);
    if (n == 0) return Results.NotFound();
    await cache.RemoveAsync($"product:{id}", ct);
    return Results.NoContent();
});
```

**IMemoryCache + 2 pod:** mỗi pod cache riêng → invalidate không đồng bộ → stale lệch. Dùng Redis/`IDistributedCache` khi scale.
