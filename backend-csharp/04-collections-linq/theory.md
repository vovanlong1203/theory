# 04 — Collections & LINQ

## 1. Chọn collection

| Loại | Khi nào |
|------|---------|
| `List<T>` | mặc định, index + thêm/xóa |
| `T[]` | kích thước cố định |
| `Dictionary<TKey,TValue>` | tra theo key O(1) |
| `HashSet<T>` | tập hợp, kiểm tra tồn tại nhanh |
| `IEnumerable<T>` | tham số đọc-một-lần (lazy) |
| `IReadOnlyList<T>` | trả ra ngoài, không cho sửa |
| `Queue<T>` / `Stack<T>` | FIFO / LIFO trong process |
| `ConcurrentDictionary<K,V>` | nhiều thread |

## 2. LINQ cơ bản

```csharp
var cheap = products
    .Where(p => p.Price < 100)
    .OrderByDescending(p => p.CreatedAt)
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToList();

var total   = items.Sum(i => i.Price * i.Qty);
var byId    = products.ToDictionary(p => p.Id);
var grouped = orders.GroupBy(o => o.Status)
                    .Select(g => new { Status = g.Key, Count = g.Count() });
var any     = products.Any(p => p.Stock == 0);
var first   = products.FirstOrDefault(p => p.Slug == slug);   // null nếu không có
var one     = products.SingleOrDefault(p => p.Sku == sku);    // throw nếu >1
```

## 3. Deferred execution (bẫy)

```csharp
var query = products.Where(p => p.Price > 10);  // chưa chạy
var list  = query.ToList();                     // chạy ở đây
```

`IEnumerable` được enumerate nhiều lần → truy vấn/loop lặp lại. Trả về API thì `ToList()`.

## 4. `IQueryable` vs `IEnumerable` (rất quan trọng với EF)

```csharp
// TỐT: filter dịch sang SQL
var rows = await db.Products
    .Where(p => p.Price > 100)
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync(ct);

// XẤU: kéo cả bảng về RAM rồi mới filter
var bad = db.Products.ToList().Where(p => p.Price > 100);
```

`AsEnumerable()`/`ToList()` là “biên” chuyển từ SQL sang memory — biết mình đang ở bên nào.

## 5. Nhóm hay dùng thực tế

```csharp
// paginate
var page = await q.Skip((pageNo - 1) * size).Take(size).ToListAsync(ct);

// map N-N
var tagNames = order.Items.SelectMany(i => i.Product.Tags).Select(t => t.Name).Distinct();

// tổng hợp
var revenueByDay = await db.Orders
    .GroupBy(o => o.CreatedAt.Date)
    .Select(g => new { Day = g.Key, Revenue = g.Sum(x => x.Total) })
    .ToListAsync(ct);
```

## 6. Async LINQ với EF

`ToListAsync`, `FirstOrDefaultAsync`, `AnyAsync`, `CountAsync`, `SumAsync` — luôn có `CancellationToken`.

---

## Checklist

- [ ] Chọn đúng `List`/`Dictionary`/`HashSet`  
- [ ] Viết chain Where/Select/GroupBy  
- [ ] Giải thích deferred execution  
- [ ] Không `ToList()` trước khi filter trên EF  

→ [05 — Async & Task](../05-async-await-tasks/theory.md)
