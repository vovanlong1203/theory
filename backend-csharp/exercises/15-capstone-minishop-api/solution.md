# Gợi ý capstone 15

## Cấu trúc

```text
Shop.sln
src/Shop.Api          Program, Endpoints, Contracts, ExceptionHandler
src/Shop.Application  IOrderService, OrderService, abstractions
src/Shop.Domain       Product, Order, OutboxMessage, exceptions
src/Shop.Infrastructure  AppDbContext, Redis, Email noop/SMTP
tests/Shop.UnitTests
tests/Shop.IntegrationTests
```

## Place order (ý)

```text
HTTP → validate → auth userId
  → BeginTransaction
  → trừ stock WHERE stock >= qty (ExecuteUpdate)
  → insert Order + Items (UnitPrice snapshot)
  → insert Outbox OrderPlaced
  → Commit → 201
BackgroundService: outbox → log/email → PublishedAt
GET product: cache-aside Redis; PATCH → DEL key
```

## Compose skeleton

```yaml
services:
  db: { image: postgres:16-alpine, … }
  redis: { image: redis:7-alpine }
  api:
    build: .
    environment:
      ConnectionStrings__Default: Host=db;Database=shop;Username=postgres;Password=pass
      ConnectionStrings__Redis: redis:6379
      Jwt__Key: "dev-only-change-me-32chars-min!!"
    ports: ["8080:8080"]
    depends_on: [db, redis]
```

## Không bắt buộc Kafka

MVP: outbox + BackgroundService/Redis list đủ email. Kafka khi có consumer thứ 2 (analytics, search) cần retention/replay — xem [redis-messaging](../../../redis-messaging/).

## Idempotent

- `processed_events(id)` cho consumer  
- Hoặc BullMQ-style `jobId = email:order:{orderId}` nếu dùng queue ngoài
