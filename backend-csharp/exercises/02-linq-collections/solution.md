# Đáp án 02

```csharp
// 1
var bigPaid = orders
    .Where(o => o.Status == OrderStatus.Paid && o.Total > 200_000m)
    .OrderByDescending(o => o.CreatedAt)
    .ToList();

// 2
var revenue = orders.Where(o => o.Status == OrderStatus.Paid).Sum(o => o.Total);

// 3
foreach (var g in orders.GroupBy(o => o.Status))
    Console.WriteLine($"{g.Key}: {g.Count()}");

// 4
var byDay = orders
    .GroupBy(o => o.CreatedAt.Date)
    .Select(g => new { Day = g.Key, Revenue = g.Sum(x => x.Total) })
    .OrderBy(x => x.Day)
    .ToList();

// 5
var topUsers = orders
    .GroupBy(o => o.UserId)
    .Select(g => new { UserId = g.Key, Spent = g.Sum(x => x.Total) })
    .OrderByDescending(x => x.Spent)
    .Take(3)
    .ToList();

// 6
var byId = orders.ToDictionary(o => o.Id);

// 7
var hasCanceled = orders.Any(o => o.Status == OrderStatus.Canceled);
var big = orders.FirstOrDefault(o => o.Total > 1_000_000m);
Console.WriteLine(big is null ? "không có đơn lớn" : $"{big.Id}");

// 8
var page2 = orders.OrderByDescending(o => o.CreatedAt).Skip(3).Take(3).ToList();

// 9 deferred
var q = orders.Where(o => o.Status == OrderStatus.Paid);
Console.WriteLine(q.Count());          // ví dụ 4
orders.Add(new Order(..., OrderStatus.Paid, ...));
Console.WriteLine(q.Count());          // 5 — query chạy LẠI trên list mới
```

Ý 9: `q` là **truy vấn**, không phải kết quả. Mỗi lần enumerate là chạy lại trên nguồn hiện tại. `q.ToList()` sẽ "đóng băng" kết quả.

Với EF thì điều này còn quan trọng hơn: mỗi enumerate = một round-trip DB.
