# Bộ câu hỏi PV — Backend C# / .NET (mid)

> Cách dùng: tự trả lời **miệng** trong 60–90 giây/câu, không đọc đáp án trước. Đánh dấu câu bí → quay lại theory.

## 1. C# ngôn ngữ (25)

1. Value type vs reference type — ví dụ mỗi loại.  
2. Stack vs heap ở mức “đủ hiểu”.  
3. `struct` khi nào hợp lý?  
4. `record` cho gì, `with` làm gì?  
5. `string` immutable nghĩa là gì, `StringBuilder` khi nào?  
6. `==` vs `Equals` vs `ReferenceEquals`.  
7. `IEquatable<T>` để làm gì?  
8. Boxing/unboxing là gì, tốn ở đâu?  
9. `int` vs `long` vs `decimal` vs `double` — chọn thế nào?  
10. `DateTime` vs `DateTimeOffset` vs `DateOnly` — lưu DB dùng gì?  
11. Nullable reference types và `!` (null-forgiving) — dùng có hại không?  
12. Pattern matching: `is`, switch expression, property pattern.  
13. `params`, optional parameter, named argument.  
14. `ref`, `out`, `in` khác nhau.  
15. Extension method — khi nào lạm dụng?  
16. `IDisposable`/`using` — vì sao cần, `IAsyncDisposable` khi nào?  
17. Generic constraint (`where T : class, new()`).  
18. Delegate vs `Func`/`Action` vs event.  
19. Closure và bẫy capture biến trong loop.  
20. `yield return` hoạt động thế nào?  
21. `sealed`, `virtual`, `override`, `new` (method hiding).  
22. Interface default implementation (C# 8) — dùng khi nào?  
23. Tuple vs record vs class cho giá trị trả về nhiều thành phần.  
24. `nameof`, `typeof`, reflection cơ bản.  
25. Attribute — ví dụ bạn từng dùng.

## 2. LINQ & collections (15)

26. `List<T>` vs `Array` vs `IReadOnlyList<T>`.  
27. `Dictionary` vs `HashSet` — độ phức tạp tra cứu.  
28. `ConcurrentDictionary` khi nào cần?  
29. `First` vs `FirstOrDefault` vs `Single` vs `SingleOrDefault`.  
30. `Any()` vs `Count() > 0` — cái nào tốt hơn, vì sao?  
31. `Select` vs `SelectMany`.  
32. `GroupBy` sinh SQL gì trong EF?  
33. `OrderBy` nhiều tiêu chí + `ThenBy`.  
34. Deferred execution — ví dụ gây bug.  
35. `ToList()` sớm gây hại thế nào trên EF query?  
36. `Skip/Take` và điều kiện bắt buộc khi paginate.  
37. `Distinct`, `Union`, `Except`, `Intersect`.  
38. `Aggregate` — có nên dùng?  
39. LINQ query syntax vs method syntax.  
40. Tối ưu: tránh enumerate nhiều lần.

## 3. Async (15)

41. `Task` vs `Thread` vs `ValueTask`.  
42. Async giúp throughput thế nào?  
43. Vì sao `.Result`/`.Wait()` xấu?  
44. `async void` — hại gì?  
45. `ConfigureAwait(false)` — cần trong ASP.NET Core?  
46. `Task.Run` khi nào hợp lý, khi nào sai?  
47. `Task.WhenAll` vs `WhenAny`.  
48. `CancellationToken`: nguồn, cách link, timeout.  
49. `OperationCanceledException` xử lý ra sao?  
50. Deadlock async xảy ra thế nào?  
51. Thread pool starvation — dấu hiệu?  
52. `SemaphoreSlim` để giới hạn concurrency.  
53. `IAsyncEnumerable<T>` dùng khi nào?  
54. Fire-and-forget trong web app — làm đúng cách nào?  
55. Retry + backoff (Polly) — cấu hình cơ bản.

## 4. ASP.NET Core (25)

56. Pipeline middleware — thứ tự và cách viết middleware.  
57. `Use` vs `Run` vs `Map`.  
58. Kestrel là gì, reverse proxy để làm gì?  
59. DI lifetime + captive dependency.  
60. `IServiceScopeFactory` dùng khi nào?  
61. `IOptions` vs `IOptionsSnapshot` vs `IOptionsMonitor`.  
62. `ValidateOnStart` giải quyết gì?  
63. Config precedence + env var `__`.  
64. Secret trong dev và prod lưu ở đâu?  
65. Model binding: route/query/body/header.  
66. Route constraint và lợi ích.  
67. `[ApiController]` thêm hành vi gì?  
68. Filter (action/exception/authorization) vs middleware.  
69. Minimal API filter (`AddEndpointFilter`).  
70. CORS: preflight, `AllowCredentials` + wildcard.  
71. `IHttpClientFactory` — vì sao không `new HttpClient()`?  
72. Idempotency cho POST — thiết kế ra sao?  
73. Versioning API — các cách.  
74. Pagination response nên trả gì?  
75. Health check liveness vs readiness.  
76. Rate limiting built-in vs Redis.  
77. Logging structured + correlation id.  
78. OpenTelemetry — 3 loại signal.  
79. Trả file/stream lớn không tốn RAM.  
80. Graceful shutdown trong ASP.NET Core.

## 5. EF Core & DB (25)

81. DbContext lifetime và vì sao không dùng song song.  
82. Change tracker làm gì?  
83. `AsNoTracking` — lợi và giới hạn.  
84. N+1: nguyên nhân, phát hiện, sửa.  
85. `Include` vs `Select` projection — chọn thế nào?  
86. `AsSplitQuery` giải quyết vấn đề gì?  
87. Lazy vs eager vs explicit loading.  
88. Migration: add/remove/script, xử lý conflict khi nhiều dev.  
89. `HasPrecision` cho tiền — vì sao cần?  
90. Fluent API vs DataAnnotations.  
91. Shadow property, `HasQueryFilter` (soft delete/multi-tenant).  
92. Value converter — ví dụ enum → string.  
93. Owned entity vs bảng riêng.  
94. `ExecuteUpdateAsync`/`ExecuteDeleteAsync` — lợi và lưu ý (không qua change tracker).  
95. Transaction: `BeginTransactionAsync`, isolation level.  
96. Optimistic vs pessimistic concurrency trong EF.  
97. `RowVersion` (SQL Server) vs `xmin` (Postgres).  
98. `DbUpdateConcurrencyException` xử lý → trả status gì?  
99. Chống oversell/double booking — SQL cụ thể.  
100. Bulk insert 100k dòng — cách nào?  
101. Đọc SQL EF sinh ra bằng cách nào?  
102. Index nào cần cho query `WHERE status = ? ORDER BY created_at DESC`?  
103. Connection pooling và `Max Pool Size`.  
104. Retry on failure (`EnableRetryOnFailure`) — khi nào bật?  
105. EF vs Dapper — tiêu chí chọn.

## 6. Kiến trúc & chất lượng (20)

106. SOLID — mỗi chữ 1 ví dụ từ code của bạn.  
107. Layered vs clean vs vertical slice — bạn chọn gì, vì sao?  
108. Repository có cần khi đã có EF?  
109. Unit of Work trong EF là gì?  
110. DTO vs entity vs domain model.  
111. Mapping tay vs AutoMapper — trade-off.  
112. MediatR giải quyết gì, chi phí gì?  
113. Domain event vs integration event.  
114. Outbox pattern — vấn đề nó giải quyết.  
115. Idempotent consumer — cách làm cụ thể.  
116. Saga/compensation — ví dụ đơn hàng + thanh toán.  
117. Feature flag — cách đơn giản.  
118. Xử lý config theo môi trường.  
119. Code review bạn tìm gì đầu tiên?  
120. Khi nào tách microservice — và khi nào không?  
121. Test pyramid trong .NET, bạn viết gì trước?  
122. `WebApplicationFactory` hoạt động thế nào?  
123. Testcontainers vs InMemory provider.  
124. Mock vs stub vs fake.  
125. Flaky test — nguyên nhân thường gặp.

## 7. Vận hành & debug (15)

126. API chậm đột ngột — 5 bước bạn làm.  
127. Memory leak trong .NET — nghi ngờ gì trước?  
128. `dotnet-counters` / `dotnet-dump` / `dotnet-trace` dùng để gì?  
129. Thread pool starvation debug thế nào?  
130. Log gì khi có sự cố production (và không log gì)?  
131. Dockerfile .NET multi-stage — vì sao copy `.csproj` trước?  
132. Image runtime nào cho ASP.NET, vì sao không dùng SDK?  
133. Chạy container non-root trong .NET.  
134. Migration khi deploy nhiều instance — xử lý ra sao?  
135. Zero-downtime deploy + DB thay đổi cột (expand/contract).  
136. Env var vs secret manager trong K8s.  
137. Health probe cấu hình sai gây gì?  
138. CI của bạn có bước gì, thứ tự nào?  
139. Cache invalidation sai gây bug gì bạn từng gặp?  
140. Xử lý sự cố “email gửi 2 lần cho khách”.

---

## Cách luyện

| Vòng | Việc |
|------|------|
| 1 | Đọc câu hỏi, tự trả lời miệng, chấm ✓/✗ |
| 2 | Với ✗: đọc theory tương ứng, viết đáp án 3–5 dòng |
| 3 | Mock 45 phút: 10 câu random + 1 design |
| 4 | Trả lời bằng **tiếng Anh** (US/UK) hoặc **tiếng Nhật** (JP) 20 câu quan trọng nhất |
