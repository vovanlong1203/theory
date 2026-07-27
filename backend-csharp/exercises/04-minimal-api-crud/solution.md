# Đáp án 04

```csharp
using System.Collections.Concurrent;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<ConcurrentDictionary<Guid, Product>>();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();

var products = app.MapGroup("/products").WithTags("Products");

products.MapGet("/", (ConcurrentDictionary<Guid, Product> store,
                      int page = 1, int size = 10, string? keyword = null) =>
{
    var q = store.Values.AsEnumerable();
    if (!string.IsNullOrWhiteSpace(keyword))
        q = q.Where(p => p.Name.Contains(keyword, StringComparison.OrdinalIgnoreCase));

    var all = q.OrderBy(p => p.Name).ToList();
    var items = all.Skip((page - 1) * size).Take(size)
                   .Select(p => new ProductDto(p.Id, p.Name, p.Price, p.Stock));

    return Results.Ok(new { items, page, size, total = all.Count });
});

products.MapGet("/{id:guid}", (Guid id, ConcurrentDictionary<Guid, Product> store) =>
    store.TryGetValue(id, out var p)
        ? Results.Ok(new ProductDto(p.Id, p.Name, p.Price, p.Stock))
        : Results.NotFound());

products.MapPost("/", (CreateProductRequest req, ConcurrentDictionary<Guid, Product> store) =>
{
    var p = new Product { Id = Guid.NewGuid(), Name = req.Name, Price = req.Price, Stock = req.Stock };
    store[p.Id] = p;
    return Results.Created($"/products/{p.Id}", new ProductDto(p.Id, p.Name, p.Price, p.Stock));
});

products.MapPut("/{id:guid}", (Guid id, UpdateProductRequest req,
                               ConcurrentDictionary<Guid, Product> store) =>
{
    if (!store.TryGetValue(id, out var p)) return Results.NotFound();
    store[id] = p with { Name = req.Name, Price = req.Price, Stock = req.Stock };
    return Results.NoContent();
});

products.MapDelete("/{id:guid}", (Guid id, ConcurrentDictionary<Guid, Product> store) =>
    store.TryRemove(id, out _) ? Results.NoContent() : Results.NotFound());

app.Run();

public record Product { public Guid Id { get; init; } public string Name { get; init; } = "";
                        public decimal Price { get; init; } public int Stock { get; init; } }
public record ProductDto(Guid Id, string Name, decimal Price, int Stock);
public record CreateProductRequest(string Name, decimal Price, int Stock);
public record UpdateProductRequest(string Name, decimal Price, int Stock);
```

```bash
curl -s localhost:5xxx/products | jq
curl -i -X POST localhost:5xxx/products -H 'Content-Type: application/json' \
  -d '{"name":"Áo","price":150000,"stock":10}'
```

Ghi chú: store singleton là chấp nhận được cho lab; production dùng DB (bài 06).
