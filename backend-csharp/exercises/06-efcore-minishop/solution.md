# Đáp án 06

```csharp
public sealed class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public DateTime CreatedAt { get; set; }
}

public sealed class Order
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public decimal Total { get; set; }
    public DateTime CreatedAt { get; set; }
    public List<OrderItem> Items { get; set; } = [];
}

public sealed class OrderItem
{
    public Guid Id { get; set; }
    public Guid OrderId { get; set; }
    public Order Order { get; set; } = null!;
    public Guid ProductId { get; set; }
    public Product Product { get; set; } = null!;
    public int Qty { get; set; }
    public decimal UnitPrice { get; set; } // snapshot lúc đặt
}

public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Product>(e =>
        {
            e.ToTable("products");
            e.Property(x => x.Name).HasMaxLength(200).IsRequired();
            e.Property(x => x.Price).HasPrecision(18, 2);
        });
        b.Entity<Order>(e =>
        {
            e.ToTable("orders");
            e.Property(x => x.Total).HasPrecision(18, 2);
            e.HasMany(x => x.Items).WithOne(i => i.Order)
             .HasForeignKey(i => i.OrderId).OnDelete(DeleteBehavior.Cascade);
        });
        b.Entity<OrderItem>(e =>
        {
            e.ToTable("order_items");
            e.Property(x => x.UnitPrice).HasPrecision(18, 2);
        });
    }
}
```

```csharp
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseNpgsql(builder.Configuration.GetConnectionString("Default")));

// seed
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync();
    if (!await db.Products.AnyAsync())
    {
        db.Products.AddRange(
            new Product { Id = Guid.NewGuid(), Name = "Áo", Price = 150_000m, Stock = 20, CreatedAt = DateTime.UtcNow },
            new Product { Id = Guid.NewGuid(), Name = "Nón", Price = 90_000m, Stock = 15, CreatedAt = DateTime.UtcNow },
            new Product { Id = Guid.NewGuid(), Name = "Giày", Price = 500_000m, Stock = 8, CreatedAt = DateTime.UtcNow });
        await db.SaveChangesAsync();
    }
}
```

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

**UnitPrice snapshot:** giá SP có thể đổi sau; order phải giữ đúng giá lúc khách đặt (hóa đơn / tranh chấp).
