# 08 — EF Core basics

## 1. DbContext

```csharp
public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();

    protected override void OnModelCreating(ModelBuilder b)
        => b.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}

builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseNpgsql(builder.Configuration.GetConnectionString("Default")));
```

DbContext là **scoped**, không thread-safe, không dùng song song.

## 2. Entity + configuration (Fluent > attribute cho schema)

```csharp
public sealed class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public DateTime CreatedAt { get; set; }
}

public sealed class ProductConfig : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> b)
    {
        b.ToTable("products");
        b.HasKey(x => x.Id);
        b.Property(x => x.Name).HasMaxLength(200).IsRequired();
        b.Property(x => x.Price).HasPrecision(18, 2);          // tiền: precision rõ
        b.Property(x => x.CreatedAt).HasDefaultValueSql("now()");
        b.HasIndex(x => x.Name);
    }
}
```

## 3. Quan hệ

```csharp
// 1-N: Order → OrderItems
public sealed class Order
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public decimal Total { get; set; }
    public List<OrderItem> Items { get; set; } = [];
}

b.HasMany(o => o.Items)
 .WithOne(i => i.Order)
 .HasForeignKey(i => i.OrderId)
 .OnDelete(DeleteBehavior.Cascade);

// N-N (EF Core 5+ tự tạo bảng join, hoặc khai báo entity join khi cần cột thêm)
b.HasMany(p => p.Tags).WithMany(t => t.Products);
```

## 4. Migration

```bash
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate -p src/Shop.Infrastructure -s src/Shop.Api
dotnet ef database update -p src/Shop.Infrastructure -s src/Shop.Api
dotnet ef migrations remove          # chưa apply
dotnet ef migrations script          # sinh SQL cho prod
```

Prod: **đừng** `EnsureCreated()`. Chạy migration qua script/pipeline hoặc `db.Database.MigrateAsync()` có kiểm soát.

## 5. CRUD

```csharp
db.Products.Add(p);                             // INSERT khi SaveChanges
var p = await db.Products.FindAsync([id], ct);  // tìm theo PK (dùng cache tracking)
p.Price = 120m;                                 // tracked → UPDATE
db.Products.Remove(p);                          // DELETE
await db.SaveChangesAsync(ct);                  // 1 transaction cho mọi thay đổi
```

`SaveChangesAsync` gói tất cả thay đổi trong **một** transaction.

## 6. Seed / data cho dev

```csharp
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync();
    if (!await db.Products.AnyAsync())
    {
        db.Products.Add(new Product { Name = "Áo", Price = 100, Stock = 10 });
        await db.SaveChangesAsync();
    }
}
```

## 7. Postgres vs SQL Server

| | Postgres | SQL Server |
|---|---|---|
| Provider | `Npgsql.EntityFrameworkCore.PostgreSQL` | `Microsoft.EntityFrameworkCore.SqlServer` |
| Thời gian | `timestamptz` (dùng `DateTime` UTC / `DateTimeOffset`) | `datetime2` |
| Tên bảng | snake_case phổ biến | PascalCase phổ biến |

JP thường SQL Server; US/UK nhiều Postgres — biết cả hai provider là lợi thế (xem [database-design 10–13](../../database-design/)).

---

## Checklist

- [ ] Tạo DbContext + config Fluent  
- [ ] Migration add/update chạy được  
- [ ] Map 1-N và N-N  
- [ ] `HasPrecision` cho tiền  

→ [09 — EF Core query & performance](../09-efcore-query-performance/theory.md)
