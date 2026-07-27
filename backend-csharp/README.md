# Backend C# / .NET

Backend **ASP.NET Core + EF Core** cho mục tiêu **mid-level**: viết API thật, DB đúng, async đúng, test được, chạy trong Docker/CI.

> Note: [NOTES-hoc-va-khong-hoc.md](./NOTES-hoc-va-khong-hoc.md) · [SCOPE.md](./SCOPE.md)  
> Tự code: [HOC-TU-CODE.md](../HOC-TU-CODE.md)  
> Nền: [database-design](../database-design/) · [docker](../docker/) · [devops](../devops/) · [redis-messaging](../redis-messaging/)

## Lý thuyết

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [.NET overview](./01-dotnet-overview/theory.md) | SDK/runtime, project, `dotnet` CLI |
| 02 | [C# essentials](./02-csharp-language-essentials/theory.md) | type, nullable, record, pattern matching |
| 03 | [OOP & SOLID](./03-oop-solid-csharp/theory.md) | interface, DI-friendly design |
| 04 | [Collections & LINQ](./04-collections-linq/theory.md) | `List`/`Dictionary`, LINQ, deferred |
| 05 | [Async & Task](./05-async-await-tasks/theory.md) | `async/await`, `CancellationToken`, sai lầm |
| 06 | [ASP.NET Core fundamentals](./06-aspnetcore-fundamentals/theory.md) | Minimal API, controller, routing, model binding |
| 07 | [DI · middleware · config · logging](./07-di-middleware-config-logging/theory.md) | lifetime, pipeline, `IOptions`, `ILogger` |
| 08 | [EF Core basics](./08-efcore-basics/theory.md) | DbContext, migration, quan hệ |
| 09 | [EF Core query & performance](./09-efcore-query-performance/theory.md) | tracking, N+1, projection, TX |
| 10 | [Validation & error handling](./10-validation-error-handling/theory.md) | DataAnnotations/FluentValidation, ProblemDetails |
| 11 | [Auth: JWT & authorization](./11-auth-jwt-authorization/theory.md) | token, claims, policy, role |
| 12 | [Testing](./12-testing-xunit-integration/theory.md) | xUnit, mock, `WebApplicationFactory` |
| 13 | [Background jobs](./13-background-jobs-hosted-services/theory.md) | `BackgroundService`, outbox, Hangfire ý |
| 14 | [Caching + Redis](./14-caching-redis-dotnet/theory.md) | `IMemoryCache`, `IDistributedCache` |
| 15 | [Architecture](./15-architecture-layers-clean/theory.md) | layered, clean-lite, vertical slice |
| 16 | [Docker & CI/CD .NET](./16-docker-cicd-dotnet/theory.md) | multi-stage, GitHub Actions |
| 17 | [Interview Q&A](./17-interview-qa/theory.md) | PV mid · [full bank](./17-interview-qa/full-question-bank.md) |
| 18 | [Mid prep](./18-mid-level-prep/theory.md) | lộ trình + mock |

## Thực hành

[`exercises/`](./exercises/README.md) · lịch: [`exercises/PRACTICE-PATH.md`](./exercises/PRACTICE-PATH.md)

```bash
dotnet --version    # cần .NET 8 hoặc 9 SDK
cd backend-csharp/exercises
```

## Tiến độ gợi ý (4–6 tuần)

| Tuần | Việc |
|------|------|
| 1 | Ch.01–05 + bài 00–03 |
| 2 | Ch.06–07 + bài 04–05 |
| 3 | Ch.08–09 + bài 06–07 |
| 4 | Ch.10–12 + bài 08–11 |
| 5 | Ch.13–16 + bài 12–14 |
| 6 | Capstone 15 + PV 17–18 |

**Song song / tiếp theo:** [backend-nodejs](../backend-nodejs/) · [backend-java](../backend-java/) — cùng pattern MiniShop, so stack.
