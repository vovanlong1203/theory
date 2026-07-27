# Phạm vi Backend C# (mid-level)

## Đủ mid khi

- [ ] Tạo API CRUD (minimal API **và** controller) từ zero  
- [ ] DI đúng lifetime, giải thích được scoped vs singleton  
- [ ] EF Core: migration, quan hệ 1-N/N-N, `Include` vs projection, `AsNoTracking`  
- [ ] Tránh N+1, biết đọc SQL EF sinh ra  
- [ ] Transaction + optimistic concurrency (`RowVersion`)  
- [ ] `async/await` đúng: không `.Result`, truyền `CancellationToken`  
- [ ] Validation + trả lỗi `ProblemDetails` nhất quán  
- [ ] JWT auth + `[Authorize]` policy/role  
- [ ] xUnit: unit test service + 1 integration test API  
- [ ] `BackgroundService` xử lý job/outbox  
- [ ] Cache Redis qua `IDistributedCache`  
- [ ] Dockerfile multi-stage + CI chạy `dotnet test`  
- [ ] Giải thích cấu trúc project (layer nào biết gì)

## Ngoài scope

CLR internals, source generators, Blazor/MAUI, Event Sourcing full, Orleans, WCF legacy, micro-optimization `Span<T>`.

## Điều kiện trước

DB cơ bản ([database-design](../database-design/) 01–08), Docker cơ bản ([docker](../docker/) 01–07).
