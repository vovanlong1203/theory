# 02 — C# essentials (cho người từ JS/TS)

## 1. Type hệ thống

```csharp
int qty = 3;                 // value type (struct)
decimal price = 19.99m;      // TIỀN dùng decimal, không double
string name = "Áo";          // reference type, immutable
DateTime now = DateTime.UtcNow;   // lưu UTC
Guid id = Guid.NewGuid();
var list = new List<string>();    // var = suy luận, vẫn static type
```

**Tiền tệ:** `decimal`. `double` sai số → đừng dùng cho giá.

## 2. Nullable reference types

```csharp
// .csproj: <Nullable>enable</Nullable>
string a = null;    // warning
string? b = null;   // OK
int? maybe = null;  // Nullable<int>

var len = b?.Length ?? 0;
ArgumentNullException.ThrowIfNull(b);
```

## 3. class vs record vs struct

```csharp
public class Order          // reference, mutable, có identity
{
    public Guid Id { get; init; }
    public decimal Total { get; set; }
}

public record ProductDto(Guid Id, string Name, decimal Price);  // so sánh theo giá trị
public readonly record struct Money(decimal Amount, string Currency);
```

DTO/response → `record` (ngắn, immutable, `with`).

```csharp
var dto2 = dto with { Price = 120m };
```

## 4. Property, init, required

```csharp
public class CreateProductRequest
{
    public required string Name { get; set; }     // buộc gán khi khởi tạo
    public decimal Price { get; init; }           // chỉ set khi tạo
    public string Slug => Name.ToLowerInvariant().Replace(' ', '-'); // computed
}
```

## 5. Pattern matching & switch expression

```csharp
string label = status switch
{
    OrderStatus.Pending  => "Chờ",
    OrderStatus.Paid     => "Đã trả",
    OrderStatus.Canceled => "Hủy",
    _ => throw new ArgumentOutOfRangeException(nameof(status))
};

if (result is { Total: > 0 } order) { /* … */ }
```

## 6. Enum + string interpolation

```csharp
public enum OrderStatus { Pending, Paid, Shipped, Canceled }
var msg = $"Order {order.Id} = {order.Total:C}";
```

## 7. Exception

```csharp
try
{
    await _repo.SaveAsync(order, ct);
}
catch (DbUpdateConcurrencyException ex)
{
    _logger.LogWarning(ex, "Conflict order {OrderId}", order.Id);
    throw new ConflictException("Order đã bị sửa");
}
```

Không `catch (Exception) { }` im lặng. Không dùng exception cho luồng bình thường.

## 8. So với TypeScript

| TS | C# |
|----|-----|
| `interface` structural | `interface` nominal (phải `: IFoo`) |
| `undefined`/`null` | chỉ `null` (+ nullable annotation) |
| `number` | `int`/`long`/`decimal`/`double` |
| `Promise<T>` | `Task<T>` |
| `Array` | `List<T>` / `T[]` |
| object literal | cần class/record |

---

## Checklist

- [ ] Chọn đúng `decimal` cho tiền  
- [ ] Dùng `record` cho DTO  
- [ ] Bật nullable, xử lý `?`  
- [ ] Viết switch expression  

→ [03 — OOP & SOLID](../03-oop-solid-csharp/theory.md)
