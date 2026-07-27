# 09 — EF Core query & performance

## 1. Tracking vs no-tracking

```csharp
// đọc thuần để trả API → AsNoTracking (nhanh, ít RAM)
var list = await db.Products.AsNoTracking().ToListAsync(ct);

// cần sửa rồi save → để tracking
var p = await db.Products.FirstAsync(x => x.Id == id, ct);
p.Stock -= 1;
await db.SaveChangesAsync(ct);
```

## 2. N+1 — lỗi phổ biến nhất

```csharp
// XẤU: 1 query orders + N query items
var orders = await db.Orders.ToListAsync(ct);
foreach (var o in orders)
    Console.WriteLine(o.Items.Count);   // lazy/explicit load từng cái

// TỐT: eager load
var orders2 = await db.Orders.Include(o => o.Items).ToListAsync(ct);

// TỐT HƠN khi chỉ cần vài field: projection
var rows = await db.Orders
    .Select(o => new OrderListDto(o.Id, o.Total, o.Items.Count))
    .ToListAsync(ct);
```

Projection thắng vì SQL chỉ lấy cột cần, không materialize entity.

## 3. Include nhiều tầng & split query

```csharp
var order = await db.Orders
    .Include(o => o.Items).ThenInclude(i => i.Product)
    .AsSplitQuery()          // tránh cartesian explosion khi nhiều collection
    .FirstOrDefaultAsync(o => o.Id == id, ct);
```

## 4. Filter/paginate đúng phía SQL

```csharp
var q = db.Products.AsNoTracking().Where(p => p.Stock > 0);
if (!string.IsNullOrWhiteSpace(keyword))
    q = q.Where(p => p.Name.Contains(keyword));

var total = await q.CountAsync(ct);
var items = await q.OrderByDescending(p => p.CreatedAt)
                   .Skip((page - 1) * size).Take(size)
                   .Select(p => new ProductDto(p.Id, p.Name, p.Price))
                   .ToListAsync(ct);
```

Luôn `OrderBy` khi paginate (không order = thứ tự không xác định).

## 5. Xem SQL EF sinh ra

```csharp
builder.Services.AddDbContext<AppDbContext>(o => o
    .UseNpgsql(cs)
    .EnableSensitiveDataLogging()   // chỉ Development
    .LogTo(Console.WriteLine, LogLevel.Information));
```

Hoặc `query.ToQueryString()`. Đọc được SQL → nối với [database-design](../../database-design/) (index, EXPLAIN).

## 6. Transaction

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);
try
{
    db.Orders.Add(order);
    await db.SaveChangesAsync(ct);

    var affected = await db.Products
        .Where(p => p.Id == productId && p.Stock >= qty)
        .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - qty), ct);

    if (affected == 0) throw new OutOfStockException(productId);

    await tx.CommitAsync(ct);
}
catch
{
    await tx.RollbackAsync(ct);
    throw;
}
```

`ExecuteUpdateAsync`/`ExecuteDeleteAsync` (EF7+) = UPDATE/DELETE trực tiếp, không load entity.

## 7. Optimistic concurrency

```csharp
public byte[]? RowVersion { get; set; }          // SQL Server
b.Property(x => x.RowVersion).IsRowVersion();

// Postgres
b.UseXminAsConcurrencyToken();
```

```csharp
try { await db.SaveChangesAsync(ct); }
catch (DbUpdateConcurrencyException) { /* 409 Conflict */ }
```

## 8. Raw SQL khi cần

```csharp
var rows = await db.Database
    .SqlQuery<RevenueRow>($"SELECT day, revenue FROM revenue_view WHERE day >= {from}")
    .ToListAsync(ct);
```

Interpolation của EF được tham số hóa (chống SQL injection). Không tự nối chuỗi.

## 9. Checklist performance

- [ ] `AsNoTracking` cho read-only  
- [ ] Không N+1 (Include/projection)  
- [ ] Paginate + OrderBy  
- [ ] Index khớp `Where`/`OrderBy` (DB side)  
- [ ] `Select` chỉ cột cần  
- [ ] Bulk bằng `ExecuteUpdate/Delete`  
- [ ] Concurrency token cho record tranh chấp  

→ [10 — Validation & error handling](../10-validation-error-handling/theory.md)
