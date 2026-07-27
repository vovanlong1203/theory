# 17 — Interview Q&A · Backend C# (mid)

> Bộ đầy đủ: [full-question-bank.md](./full-question-bank.md)

## A. C# ngôn ngữ

**1. `class` vs `record` vs `struct`?**  
`class` reference + identity; `record` so sánh theo giá trị, có `with`, tốt cho DTO; `struct` value type, copy khi truyền, dùng cho object nhỏ immutable.

**2. Vì sao tiền dùng `decimal`?**  
`double`/`float` là nhị phân dấu phẩy động → sai số (`0.1 + 0.2 != 0.3`). `decimal` chính xác thập phân 28–29 chữ số, đúng cho tiền/kế toán.

**3. Nullable reference types giải quyết gì?**  
Compiler cảnh báo khả năng null khi bật `<Nullable>enable</Nullable>` → giảm `NullReferenceException` runtime. `string` khác `string?` về ý định.

**4. `IEnumerable` vs `IQueryable`?**  
`IEnumerable` thực thi trong memory (LINQ to Objects). `IQueryable` dựng expression tree → provider (EF) dịch sang SQL. `ToList()` trên IQueryable là điểm chuyển sang memory.

**5. Deferred execution là gì, bẫy ở đâu?**  
Query chỉ chạy khi enumerate. Bẫy: enumerate 2 lần = query 2 lần; biến trong closure thay đổi trước khi chạy.

## B. Async

**6. `async/await` giúp gì?**  
Nhả thread khi chờ I/O → tăng throughput (số request đồng thời), không làm 1 request nhanh hơn.

**7. Vì sao không `.Result` / `.Wait()`?**  
Block thread pool, có thể deadlock (context cũ), giấu exception trong `AggregateException`. Luôn `await`.

**8. `async void` sai chỗ nào?**  
Không await được, exception không bắt được bằng try/catch bên gọi → crash process. Chỉ dùng cho event handler UI.

**9. `CancellationToken` để làm gì?**  
Hủy công việc khi client ngắt/timeout, giải phóng tài nguyên. Phải truyền xuống tận DB/HTTP call.

**10. `Task.WhenAll` lưu ý?**  
Chỉ cho việc **độc lập**; không dùng chung một `DbContext` (không thread-safe); exception gom lại, `await` chỉ throw lỗi đầu tiên.

## C. ASP.NET Core

**11. DI lifetime khác nhau thế nào? Nêu bẫy.**  
Singleton (cả app), Scoped (1 request), Transient (mỗi lần resolve). Bẫy captive dependency: singleton giữ scoped `DbContext` → dùng `IServiceScopeFactory` tạo scope.

**12. Middleware order quan trọng chỗ nào?**  
Pipeline theo thứ tự đăng ký: `UseExceptionHandler` sớm nhất, `UseAuthentication` trước `UseAuthorization`, `UseCors` trước endpoint.

**13. Minimal API vs Controller chọn gì?**  
Minimal: ít boilerplate, service/microservice nhỏ. Controller: nhiều convention, filter, phù hợp team lớn/enterprise. Cả hai cùng pipeline; chọn theo team và độ phức tạp.

**14. Tại sao không trả entity EF ra API?**  
Rò rỉ field nội bộ, vòng lặp navigation khi serialize, đổi schema là phá contract, over-fetch. Dùng DTO/projection.

**15. Cấu hình đọc từ đâu, override thế nào?**  
appsettings → appsettings.{Env} → user secrets (dev) → env var → CLI args (sau thắng trước). Env lồng nhau dùng `__`.

## D. EF Core

**16. N+1 là gì, phát hiện & sửa?**  
1 query lấy list + N query lấy quan hệ. Phát hiện qua log SQL/`ToQueryString`. Sửa: `Include` hoặc projection `Select`.

**17. `AsNoTracking` khi nào?**  
Query read-only trả API — bỏ change tracker → nhanh, ít RAM. Không dùng khi cần sửa rồi `SaveChanges`.

**18. `SaveChanges` có transaction không?**  
Có — mọi thay đổi trong một `SaveChanges` nằm trong 1 transaction. Nhiều nghiệp vụ cần nhiều `SaveChanges`/nhiều lệnh → `BeginTransactionAsync`.

**19. Chống oversell (2 người mua cùng lúc)?**  
`UPDATE products SET stock = stock - @q WHERE id = @id AND stock >= @q` (kiểm tra `affected rows`), hoặc optimistic concurrency `RowVersion`/`xmin`, trong transaction. Không tin cache/đọc-rồi-ghi.

**20. Migration trên production?**  
Sinh SQL script (`dotnet ef migrations script -i`) chạy có review, hoặc job/init container; tránh `MigrateAsync()` khi nhiều instance start song song; không `EnsureCreated`.

## E. Chất lượng & vận hành

**21. Trả lỗi API thế nào cho chuẩn?**  
`ProblemDetails` (RFC 7807) + status đúng (400/401/403/404/409/422/500), global exception handler map exception → status, không rò stack trace.

**22. Test gì ở mức mid?**  
Unit cho logic tiền/trạng thái, integration `WebApplicationFactory` cho luồng API + DB (Testcontainers), mock dependency ngoài (email/payment/clock).

**23. Cache ở đâu, invalidate ra sao?**  
`IDistributedCache`/Redis cho multi-instance, cache-aside + TTL + jitter, ghi DB trước rồi `Remove` key. Không cache stock/số dư làm chân lý.

**24. Job nền trong .NET?**  
`BackgroundService` (+ scope, try/catch, `ct`), outbox để không dual-write, Hangfire khi cần cron/dashboard/retry persistent. Scale >1 instance cần lock/leader election.

**25. 401 vs 403? Logout JWT?**  
401 = chưa/không xác thực được; 403 = xác thực rồi nhưng thiếu quyền. JWT stateless không revoke trực tiếp → TTL ngắn + refresh token rotate (+ blacklist nếu bắt buộc).

---

## Câu bạn nên hỏi lại

- Stack cụ thể: .NET mấy, EF hay Dapper, DB gì?  
- Có test tự động không, coverage thực tế?  
- Deploy ra sao (container/K8s/VM), ai chạy migration?  
- Code review & branching thế nào?

## Red flag khi trả lời

Dùng `.Result` trong ví dụ · trả entity EF · “EF chậm nên phải Dapper” không đo · không biết vì sao `decimal` · “test sau khi xong feature” · cache stock.

→ [18 — Mid prep](../18-mid-level-prep/theory.md)
