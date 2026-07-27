# Đáp án 01

```csharp
public record Product(Guid Id, string Name, decimal Price, int Stock);

public enum OrderStatus { Pending, Paid, Shipped, Canceled }

public record OrderItem(Product Product, int Qty)
{
    public decimal Subtotal => Product.Price * Qty;
}

public sealed class Order
{
    public Guid Id { get; init; } = Guid.NewGuid();
    public List<OrderItem> Items { get; init; } = [];
    public OrderStatus Status { get; set; } = OrderStatus.Pending;
    public decimal Total => Items.Sum(i => i.Subtotal);
}

static string Describe(OrderStatus status) => status switch
{
    OrderStatus.Pending  => "Chờ xử lý",
    OrderStatus.Paid     => "Đã thanh toán",
    OrderStatus.Shipped  => "Đang giao",
    OrderStatus.Canceled => "Đã hủy",
    _ => throw new ArgumentOutOfRangeException(nameof(status))
};

var products = new List<Product>
{
    new(Guid.NewGuid(), "Áo thun", 150_000m, 10),
    new(Guid.NewGuid(), "Nón", 90_000m, 5)
};

var order = new Order
{
    Items = { new OrderItem(products[0], 2), new OrderItem(products[1], 1) }
};

Console.WriteLine($"Order {order.Id} — {Describe(order.Status)} — {order.Total:N0} đ");

Product? FindByName(string name) =>
    products.FirstOrDefault(p => p.Name.Equals(name, StringComparison.OrdinalIgnoreCase));

var found = FindByName("nón");
Console.WriteLine(found is null ? "Không thấy" : $"Thấy {found.Name}");
Console.WriteLine(FindByName("Xxx")?.Name ?? "(mặc định)");

Console.WriteLine($"double : {0.1 + 0.2 == 0.3}");        // False
Console.WriteLine($"decimal: {0.1m + 0.2m == 0.3m}");     // True
```

`double` sai vì 0.1/0.2 không biểu diễn hữu hạn ở hệ nhị phân; `decimal` dùng cơ số 10.
