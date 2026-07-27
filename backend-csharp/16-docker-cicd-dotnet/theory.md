# 16 — Docker & CI/CD cho .NET

> Nền: [docker](../../docker/) · [devops](../../devops/)

## 1. Dockerfile multi-stage

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.sln .
COPY src/Shop.Api/*.csproj src/Shop.Api/
COPY src/Shop.Domain/*.csproj src/Shop.Domain/
COPY src/Shop.Infrastructure/*.csproj src/Shop.Infrastructure/
RUN dotnet restore                      # cache layer restore
COPY . .
RUN dotnet publish src/Shop.Api -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
USER $APP_UID
ENTRYPOINT ["dotnet", "Shop.Api.dll"]
```

Điểm chính: copy `.csproj` trước → `restore` được cache; image runtime là `aspnet` (không kèm SDK); chạy non-root.

`.dockerignore`:

```text
bin/
obj/
**/bin
**/obj
.git
```

## 2. Compose (api + db + redis + worker)

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: shop
      POSTGRES_PASSWORD: pass
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine

  api:
    build:
      context: .
      dockerfile: src/Shop.Api/Dockerfile
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ConnectionStrings__Default: Host=db;Database=shop;Username=postgres;Password=pass
      ConnectionStrings__Redis: redis:6379
    ports: ["8080:8080"]
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_started }

  worker:
    build:
      context: .
      dockerfile: src/Shop.Worker/Dockerfile
    environment:
      ConnectionStrings__Default: Host=db;Database=shop;Username=postgres;Password=pass
    depends_on:
      db: { condition: service_healthy }

volumes:
  pgdata:
```

Config .NET đọc env `__` → khớp `ConnectionStrings:Default`.

## 3. Migration khi deploy

| Cách | Ghi chú |
|------|---------|
| `dotnet ef migrations script -i -o migrate.sql` rồi chạy trong pipeline | An toàn nhất cho prod |
| `db.Database.MigrateAsync()` lúc startup | Tiện dev/nhỏ; nguy hiểm khi nhiều instance start cùng lúc |
| Job/init container riêng | K8s pattern chuẩn |

## 4. GitHub Actions CI

```yaml
name: ci
on:
  push: { branches: [main] }
  pull_request:

jobs:
  build-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_PASSWORD: pass
          POSTGRES_DB: shop_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "8.0.x"
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release --logger "trx;LogFileName=test.trx"
        env:
          ConnectionStrings__Default: Host=localhost;Database=shop_test;Username=postgres;Password=pass
      - run: dotnet format --verify-no-changes   # optional: kiểm tra format
```

## 5. Build & push image

```yaml
  docker:
    needs: build-test
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: src/Shop.Api/Dockerfile
          push: true
          tags: ghcr.io/${{ github.repository }}/api:${{ github.sha }}
```

## 6. Cấu hình production

- `ASPNETCORE_ENVIRONMENT=Production`  
- Secret qua env/secret manager, **không** `appsettings.json` commit  
- `/health` cho probe; `/health/ready` tách readiness nếu cần  
- Log ra stdout (container thu log)  
- `DOTNET_gcServer=1` mặc định cho ASP.NET; giới hạn RAM container thì set `DOTNET_GCHeapHardLimit` khi cần  

---

## Checklist

- [ ] Dockerfile multi-stage, image runtime `aspnet`, non-root  
- [ ] `.dockerignore` có `bin/obj`  
- [ ] Compose api+db+redis chạy được  
- [ ] CI: restore → build → test (có DB service)  
- [ ] Biết cách chạy migration khi deploy  

→ [17 — Interview Q&A](../17-interview-qa/theory.md)
