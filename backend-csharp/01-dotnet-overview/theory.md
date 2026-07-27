# 01 — .NET overview

## 1. Từ vựng

| Từ | Nghĩa |
|----|-------|
| **.NET SDK** | Bộ build/CLI (`dotnet build`, `dotnet new`) |
| **Runtime** | Phần chạy app (CLR + BCL) |
| **BCL** | Thư viện chuẩn (`System.*`) |
| **.NET Framework 4.x** | Bản cũ, Windows-only (legacy, JP còn nhiều) |
| **.NET 8 / 9** | Bản hiện đại, cross-platform — học bản này |
| **LTS** | Bản hỗ trợ dài (8 là LTS) |

## 2. Project & solution

```bash
dotnet new webapi -n Shop.Api        # API (controller hoặc minimal)
dotnet new classlib -n Shop.Domain
dotnet new xunit -n Shop.Tests
dotnet new sln -n Shop
dotnet sln add Shop.Api Shop.Domain Shop.Tests
dotnet add Shop.Api reference Shop.Domain
dotnet add Shop.Tests reference Shop.Api
```

- `.csproj` = file project (XML), khai báo `TargetFramework`, package.  
- `dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL`  
- `dotnet restore` / `build` / `run` / `test` / `publish`

## 3. File cấu trúc điển hình

```text
Shop.sln
src/
  Shop.Api/        Program.cs, Endpoints|Controllers, appsettings.json
  Shop.Domain/     entity, value object
  Shop.Infrastructure/  DbContext, repository, external client
tests/
  Shop.Tests/
```

## 4. Program.cs (.NET 8 style)

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.MapGet("/health", () => Results.Ok(new { ok = true }));
app.Run();
```

Không còn `Startup.cs` bắt buộc (top-level statements + `WebApplication`).

## 5. Publish

```bash
dotnet publish -c Release -o out
dotnet out/Shop.Api.dll
```

`-c Release` bắt buộc khi build image (xem ch.16).

---

## Checklist

- [ ] Tạo được solution nhiều project + reference  
- [ ] Biết SDK vs runtime  
- [ ] Chạy `/health` bằng minimal API  

→ [02 — C# essentials](../02-csharp-language-essentials/theory.md)
