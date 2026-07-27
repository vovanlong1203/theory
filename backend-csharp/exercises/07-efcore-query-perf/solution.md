# Đáp án 07

## N+1 vs projection

```csharp
// XẤU (N+1 nếu lazy hoặc load riêng từng Items)
var orders = await db.Orders.ToListAsync(ct);
foreach (var o in orders) _ = o.Items.Count;

// TỐT
var list = await db.Orders.AsNoTracking()
    .Select(o => new OrderListDto(o.Id, o.Total, o.Items.Count, o.CreatedAt))
    .ToListAsync(ct);
```

## Trừ kho an toàn

```csharp
app.MapPost("/orders", async (PlaceOrderRequest req, AppDbContext db, CancellationToken ct) =>
{
    await using var tx = await db.Database.BeginTransactionAsync(ct);
    var order = new Order
    {
        Id = Guid.NewGuid(),
        UserId = req.UserId,
        CreatedAt = DateTime.UtcNow,
        Items = []
    };

    decimal total = 0;
    foreach (var line in req.Items)
    {
        var product = await db.Products.AsNoTracking()
            .FirstOrDefaultAsync(p => p.Id == line.ProductId, ct);
        if (product is null) return Results.NotFound();

        var affected = await db.Products
            .Where(p => p.Id == line.ProductId && p.Stock >= line.Qty)
            .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - line.Qty), ct);

        if (affected == 0)
            return Results.Problem(title: "Out of stock", statusCode: 409);

        order.Items.Add(new OrderItem
        {
            Id = Guid.NewGuid(),
            ProductId = line.ProductId,
            Qty = line.Qty,
            UnitPrice = product.Price
        });
        total += product.Price * line.Qty;
    }

    order.Total = total;
    db.Orders.Add(order);
    await db.SaveChangesAsync(ct);
    await tx.CommitAsync(ct);
    return Results.Created($"/orders/{order.Id}", new { order.Id, order.Total });
});
```

**Race:** hai request cùng đọc stock=1 rồi cả hai trừ → âm. `UPDATE … WHERE stock >= qty` + kiểm tra rows affected là atomic ở DB.

Bật log SQL:

```csharp
.UseNpgsql(cs).LogTo(Console.WriteLine, LogLevel.Information)
```
