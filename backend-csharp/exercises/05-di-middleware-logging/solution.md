# Đáp án 05

```csharp
public interface IIdProvider { Guid Id { get; } }
public sealed class IdProvider : IIdProvider { public Guid Id { get; } = Guid.NewGuid(); }

public interface ISingletonId : IIdProvider;
public interface IScopedId : IIdProvider;
public interface ITransientId : IIdProvider;

public sealed class SingletonId : IdProvider, ISingletonId;
public sealed class ScopedId    : IdProvider, IScopedId;
public sealed class TransientId : IdProvider, ITransientId;

builder.Services.AddSingleton<ISingletonId, SingletonId>();
builder.Services.AddScoped<IScopedId, ScopedId>();
builder.Services.AddTransient<ITransientId, TransientId>();

app.MapGet("/lifetime", (ISingletonId s1, ISingletonId s2,
                         IScopedId sc1, IScopedId sc2,
                         ITransientId t1, ITransientId t2) =>
    Results.Ok(new
    {
        singleton = new[] { s1.Id, s2.Id },   // giống nhau, giống cả giữa 2 request
        scoped    = new[] { sc1.Id, sc2.Id }, // giống trong 1 request, khác giữa request
        transient = new[] { t1.Id, t2.Id }    // khác nhau mọi lần
    }));
```

## Middleware

```csharp
app.Use(async (ctx, next) =>
{
    var requestId = ctx.Request.Headers["X-Request-Id"].FirstOrDefault()
                    ?? Guid.NewGuid().ToString("N");
    ctx.Response.Headers["X-Request-Id"] = requestId;

    var logger = ctx.RequestServices.GetRequiredService<ILogger<Program>>();
    using var scope = logger.BeginScope(new Dictionary<string, object> { ["RequestId"] = requestId });

    var sw = Stopwatch.StartNew();
    await next(ctx);
    logger.LogInformation("{Method} {Path} → {Status} in {Ms}ms",
        ctx.Request.Method, ctx.Request.Path, ctx.Response.StatusCode, sw.ElapsedMilliseconds);
});
```

## Options

```csharp
public sealed class ShopOptions
{
    [Required] public string Name { get; init; } = "";
    [Range(1, 100)] public int MaxItemsPerOrder { get; init; } = 10;
}

builder.Services.AddOptions<ShopOptions>()
    .Bind(builder.Configuration.GetSection("Shop"))
    .ValidateDataAnnotations()
    .ValidateOnStart();

app.MapGet("/config", (IOptions<ShopOptions> o) => Results.Ok(o.Value));
```

```bash
Shop__MaxItemsPerOrder=99 dotnet run     # env thắng appsettings.json
```

Env var thắng vì provider được thêm sau file config (sau override trước).
