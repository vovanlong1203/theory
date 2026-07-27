# Thực hành Backend C# / .NET

> [HOC-TU-CODE.md](../../HOC-TU-CODE.md) · Lịch: [PRACTICE-PATH.md](./PRACTICE-PATH.md) · Template: [_template.md](./_template.md)  
> Infra dùng chung: [`_shared/`](./_shared/)

## Cách làm mỗi bài

1. Đọc `brief.md` → copy `_template.md` thành `my-answer.md` trong thư mục bài.  
2. **Tự code** (≥25–40 phút trước khi bí). Gõ tay, không paste solution.  
3. Chạy được → mở `solution.md` đối chiếu.  
4. Ghi 3 dòng bài học + tự chấm.

| # | Bài | Focus | ★ | Thời gian |
|---|-----|--------|---|-----------|
| [00](./00-drills/) | Drills | Khái niệm C#/.NET | ★ | 20–30p |
| [01](./01-csharp-console-basics/) | Console + type | record, decimal, nullable | ★ | 45–60p |
| [02](./02-linq-collections/) | LINQ | Where/Select/GroupBy | ★★ | 60–75p |
| [03](./03-async-await-lab/) | Async | Task, WhenAll, ct | ★★ | 60–90p |
| [04](./04-minimal-api-crud/) | Minimal API | CRUD in-memory | ★★ | 90p |
| [05](./05-di-middleware-logging/) | DI + middleware | lifetime, log request | ★★ | 60–90p |
| [06](./06-efcore-minishop/) | EF Core | migration, 1-N | ★★ | 2h |
| [07](./07-efcore-query-perf/) | Query perf | N+1, projection, TX | ★★★ | 2h |
| [08](./08-validation-problemdetails/) | Validation | ProblemDetails, handler | ★★ | 75p |
| [09](./09-jwt-auth/) | JWT | login, policy, ownership | ★★★ | 2h |
| [10](./10-xunit-unit-tests/) | xUnit | Fact/Theory, mock | ★★ | 75p |
| [11](./11-integration-tests/) | Integration | WebApplicationFactory | ★★★ | 2h |
| [12](./12-background-worker-outbox/) | Background job | BackgroundService + outbox | ★★★ | 2h |
| [13](./13-redis-cache-dotnet/) | Cache | IDistributedCache | ★★ | 75p |
| [14](./14-docker-ci-dotnet/) | Docker + CI | multi-stage, Actions | ★★ | 2h |
| [15](./15-capstone-minishop-api/) | Capstone | MiniShop API đầy đủ | ★★★ | 2–3 ngày |

## Yêu cầu máy

- .NET 8 SDK (`dotnet --version` → 8.x hoặc 9.x)  
- Docker (bài 06+ cho Postgres/Redis)  
- `dotnet-ef` tool (bài 06+)

Bài 06 trở đi nối trực tiếp với [database-design](../../database-design/) và [redis-messaging](../../redis-messaging/).
