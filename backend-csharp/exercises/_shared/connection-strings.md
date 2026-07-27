# Connection string dùng cho bài tập

## appsettings.Development.json

```json
{
  "ConnectionStrings": {
    "Default": "Host=localhost;Port=5432;Database=shop;Username=postgres;Password=pass",
    "Redis": "localhost:6379"
  }
}
```

## Khi API chạy trong container (Compose)

```text
ConnectionStrings__Default=Host=db;Port=5432;Database=shop;Username=postgres;Password=pass
ConnectionStrings__Redis=redis:6379
```

## Package hay dùng

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package StackExchange.Redis
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
dotnet add package FluentValidation.AspNetCore
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer

# test
dotnet add package xunit
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Moq
dotnet add package Testcontainers.PostgreSql
```
