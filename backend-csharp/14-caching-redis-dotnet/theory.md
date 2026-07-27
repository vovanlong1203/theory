# 14 — Caching trong .NET (memory + Redis)

## 1. Chọn loại cache

| Loại | Phạm vi | Dùng khi |
|------|---------|----------|
| `IMemoryCache` | 1 process | 1 instance, data nhỏ, đọc rất nhiều |
| `IDistributedCache` (Redis) | nhiều instance | scale >1 pod, cần share |
| `HybridCache` (.NET 9) | L1 memory + L2 Redis | tốt nhất khi có cả hai |
| Response caching / CDN | HTTP layer | static, public GET |

Scale 2 instance mà dùng `IMemoryCache` → mỗi instance một bản, invalidate không đồng bộ.

## 2. IMemoryCache

```csharp
builder.Services.AddMemoryCache();

public async Task<ProductDto?> GetAsync(Guid id, CancellationToken ct)
{
    return await cache.GetOrCreateAsync($"product:{id}", async entry =>
    {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
        return await db.Products.AsNoTracking()
            .Where(p => p.Id == id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .FirstOrDefaultAsync(ct);
    });
}
```

## 3. Redis qua IDistributedCache

```csharp
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis"); // "redis:6379"
    o.InstanceName = "shop:";
});
```

```csharp
public async Task<ProductDto?> GetAsync(Guid id, CancellationToken ct)
{
    var key = $"product:{id}";
    var cached = await cache.GetStringAsync(key, ct);
    if (cached is not null) return JsonSerializer.Deserialize<ProductDto>(cached);

    var dto = await LoadFromDbAsync(id, ct);
    if (dto is not null)
    {
        await cache.SetStringAsync(key, JsonSerializer.Serialize(dto),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) },
            ct);
    }
    return dto;
}

public async Task UpdateAsync(Guid id, UpdateProductRequest req, CancellationToken ct)
{
    // ghi DB trước
    await db.Products.Where(p => p.Id == id)
        .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, req.Price), ct);
    await cache.RemoveAsync($"product:{id}", ct);      // invalidate
}
```

## 4. Khi cần API Redis đầy đủ

`IDistributedCache` chỉ có get/set/remove. Cần INCR, ZSET, lock, pub/sub → dùng `StackExchange.Redis` trực tiếp:

```csharp
builder.Services.AddSingleton<IConnectionMultiplexer>(
    _ => ConnectionMultiplexer.Connect(cs));           // singleton, thread-safe

var db = mux.GetDatabase();
var count = await db.StringIncrementAsync($"rl:{ip}:{minute}");
if (count == 1) await db.KeyExpireAsync($"rl:{ip}:{minute}", TimeSpan.FromSeconds(70));
```

## 5. Rate limiting built-in (.NET 7+)

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.AddFixedWindowLimiter("fixed", opt =>
    {
        opt.PermitLimit = 5;
        opt.Window = TimeSpan.FromMinutes(1);
    });
});
app.UseRateLimiter();
app.MapPost("/orders", PlaceOrder).RequireRateLimiting("fixed");
```

Built-in là **per-instance**; giới hạn toàn cụm → Redis counter.

## 6. Nguyên tắc cache

- Key có prefix + version: `shop:v1:product:{id}`  
- TTL luôn có, thêm jitter tránh hết hạn đồng loạt  
- **Không cache** stock lúc checkout, số dư ví, data phân quyền theo user (trừ khi key gồm userId)  
- Ghi DB trước, invalidate sau  
- Đo hit ratio trước khi tối ưu tiếp  

## 7. Session / distributed state

```csharp
builder.Services.AddStackExchangeRedisCache(…);
builder.Services.AddSession();
```

API stateless (JWT) thì thường không cần session — chỉ web app truyền thống.

---

## Checklist

- [ ] Cache-aside bằng `IDistributedCache`  
- [ ] Invalidate khi update  
- [ ] Biết vì sao `IMemoryCache` sai khi scale  
- [ ] Multiplexer là singleton  

→ [15 — Architecture](../15-architecture-layers-clean/theory.md)
