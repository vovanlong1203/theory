# Đáp án 03

```csharp
using System.Diagnostics;

static async Task<string> GetUserAsync(CancellationToken ct)
{
    await Task.Delay(1000, ct);
    return "user";
}
// GetOrdersAsync / GetRecommendationsAsync tương tự

// tuần tự
var sw = Stopwatch.StartNew();
var u1 = await GetUserAsync(default);
var o1 = await GetOrdersAsync(default);
var r1 = await GetRecommendationsAsync(default);
Console.WriteLine($"Sequential: {sw.ElapsedMilliseconds}ms");   // ~3000

// song song
sw.Restart();
var tUser = GetUserAsync(default);
var tOrders = GetOrdersAsync(default);
var tRecs = GetRecommendationsAsync(default);
await Task.WhenAll(tUser, tOrders, tRecs);
Console.WriteLine($"Parallel: {sw.ElapsedMilliseconds}ms");      // ~1000

// cancel
using var cts = new CancellationTokenSource();
cts.CancelAfter(500);
try { await GetUserAsync(cts.Token); }
catch (OperationCanceledException) { Console.WriteLine("Đã hủy"); }

// timeout riêng (linked)
using var linked = CancellationTokenSource.CreateLinkedTokenSource(appCt);
linked.CancelAfter(TimeSpan.FromMilliseconds(300));

// giới hạn concurrency
var gate = new SemaphoreSlim(3);
var jobs = Enumerable.Range(1, 10).Select(async i =>
{
    await gate.WaitAsync();
    try
    {
        Console.WriteLine($"start {i} at {DateTime.Now:HH:mm:ss.fff}");
        await Task.Delay(500);
        Console.WriteLine($"end   {i} at {DateTime.Now:HH:mm:ss.fff}");
    }
    finally { gate.Release(); }
});
await Task.WhenAll(jobs);
```

**`.Result` xấu:** block thread đang chờ, ăn thread pool; trong context có SynchronizationContext (WinForms/ASP.NET cũ) gây deadlock; exception bọc trong `AggregateException`.

**DbContext + WhenAll:** `DbContext` không thread-safe, chỉ 1 operation tại một thời điểm → `InvalidOperationException` ("A second operation was started..."). Muốn song song: mỗi task một scope/context riêng.
