# 05 — Async / await / Task

## 1. Mô hình

```csharp
public async Task<Order?> GetAsync(Guid id, CancellationToken ct)
{
    return await _db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
}
```

- `Task` = `Promise` (nhưng **hot**: đã bắt đầu chạy).  
- `await` nhả thread khi chờ I/O → server phục vụ request khác.  
- Async **không** làm 1 request nhanh hơn; nó làm **throughput** cao hơn.

## 2. Sai lầm chết người

| Sai | Vì sao | Đúng |
|-----|--------|------|
| `.Result` / `.Wait()` | deadlock / block thread pool | `await` |
| `async void` | không await được, exception không bắt được | `async Task` |
| `Task.Run` bọc I/O | thêm thread vô ích | gọi API async trực tiếp |
| Không truyền `CancellationToken` | request cancel vẫn chạy tiếp | truyền xuống tận DB call |
| `await` trong `foreach` cho việc độc lập | chạy tuần tự | `Task.WhenAll` |

```csharp
// song song việc độc lập
var userTask  = _users.GetAsync(id, ct);
var orderTask = _orders.GetRecentAsync(id, ct);
await Task.WhenAll(userTask, orderTask);
var user = await userTask;
```

Lưu ý: **không** dùng cùng một `DbContext` song song (nó không thread-safe) — dùng scope/context riêng.

## 3. CancellationToken

```csharp
app.MapGet("/orders", async (AppDbContext db, CancellationToken ct) =>
    await db.Orders.AsNoTracking().ToListAsync(ct));
```

ASP.NET Core tự bind `ct` từ request aborted. Timeout tự tạo:

```csharp
using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
cts.CancelAfter(TimeSpan.FromSeconds(5));
await http.GetAsync(url, cts.Token);
```

## 4. ValueTask, ConfigureAwait

- `ValueTask<T>`: tối ưu hot path (cache hit) — không cần sớm.  
- `ConfigureAwait(false)`: quan trọng trong **library**; ASP.NET Core (không SynchronizationContext) không bắt buộc.

## 5. Exception trong async

```csharp
try { await DoAsync(ct); }
catch (OperationCanceledException) { /* client hủy — thường log Debug */ }
catch (HttpRequestException ex) { _logger.LogError(ex, "Call payment failed"); throw; }
```

`Task.WhenAll` gom nhiều lỗi → `AggregateException`; `await` chỉ throw lỗi đầu (xem `task.Exception` nếu cần hết).

## 6. Fire-and-forget an toàn

Không `_ = SendEmailAsync();` trong request. Dùng `BackgroundService` / queue (ch.13).

---

## Checklist

- [ ] Không `.Result` trong code mình  
- [ ] Truyền `ct` xuống DB/HTTP  
- [ ] Dùng `WhenAll` cho việc độc lập  
- [ ] Biết vì sao không dùng chung DbContext song song  

→ [06 — ASP.NET Core fundamentals](../06-aspnetcore-fundamentals/theory.md)
