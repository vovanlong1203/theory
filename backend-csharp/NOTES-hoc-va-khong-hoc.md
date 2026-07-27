# Note — Nên học / Không học (Backend C#)

> Doanh nghiệp cần: **API ASP.NET Core chạy đúng**, **EF Core không N+1**, **async không deadlock**, **test được**, **deploy container**. Không cần biết CLR internals ngày đầu.

---

## Nên học

| Nội dung | Vì sao |
|----------|--------|
| C# hiện đại: `record`, nullable reference, pattern matching | Code base mới dùng nhiều |
| `async/await` + `CancellationToken` | Mọi I/O trong .NET |
| DI built-in + lifetime (singleton/scoped/transient) | Sai lifetime = bug production |
| Minimal API **và** Controller | JP nhiều controller, US/UK nhiều minimal API |
| EF Core: migration, quan hệ, `AsNoTracking`, projection | 80% việc data |
| Transaction + concurrency (RowVersion) | Đơn hàng, tồn kho |
| ProblemDetails + global exception handler | API tử tế |
| JWT + policy authorization | Yêu cầu chuẩn |
| xUnit unit + integration `WebApplicationFactory` | PV mid hay hỏi |
| `BackgroundService` + outbox | Job nền, nối [redis-messaging](../redis-messaging/) |
| `IMemoryCache` / `IDistributedCache` (Redis) | Performance |
| Dockerfile multi-stage + CI dotnet test | Nối [docker](../docker/) / [devops](../devops/) |
| Layered / clean-lite | Trả lời “cấu trúc project của bạn?” |

---

## Không học sớm

| Nội dung | Lý do |
|----------|--------|
| CLR/GC internals, `Span<T>` tối ưu vi mô | Chỉ cần khi tối ưu thật |
| Reflection/Source generator nâng cao | Framework author |
| WPF/WinForms/MAUI | Khác hướng (trừ khi JD yêu cầu) |
| WCF, .NET Framework 4.x legacy | Chỉ học khi dự án maintain (JP có, học khi cần) |
| Full DDD + CQRS + Event Sourcing | Dễ over-engineer; biết khái niệm là đủ |
| gRPC, SignalR, Orleans, Blazor | Chọn khi JD cần |
| AutoMapper/MediatR “bắt buộc” | Biết tồn tại; viết tay trước cho hiểu |
| Micro-benchmark, Dapper vs EF war | Sau khi có API chạy đúng |

---

## Thứ tự

```text
C# ngôn ngữ (async, LINQ)
  → ASP.NET Core (DI, middleware, endpoint)
  → EF Core (migration → query → performance)
  → Validation/Auth/Test
  → Background job + cache
  → Docker/CI + architecture
```

---

## Ghi chú thị trường

| | Nhật (業務) | US/UK |
|---|---|---|
| Stack hay gặp | .NET Framework/Core mix, SQL Server, controller + layered | .NET 8/9, minimal API, Postgres, container |
| PV thiên về | quy trình, spec, maintain, giải thích rõ ràng | design, test, trade-off, performance |
| Cần thêm | đọc spec JP, comment/doc kỹ | trình bày trade-off bằng tiếng Anh |
