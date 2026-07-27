# Gợi ý capstone 09

## Kiến trúc tối thiểu

```text
compose: db · redis · api · worker · (relay có thể gộp worker)

api:
  POST /orders → RL → TX(order, stock, outbox) → 201
  GET /products/:id → cache-aside
  PATCH /products/:id → DB + DEL cache

worker:
  poll outbox OR consume BullMQ
  send email (log) + mark processed / job complete

batch:
  SELECT count(*) FROM orders WHERE created_at::date = today
  → write daily_summary.json
```

## Compose skeleton

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: minishop
    ports: ["5432:5432"]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  api:
    build: ./api
    environment:
      DATABASE_URL: postgres://postgres:pass@db:5432/minishop
      REDIS_URL: redis://redis:6379
    ports: ["3000:3000"]
    depends_on: [db, redis]
  worker:
    build: ./worker
    environment:
      DATABASE_URL: postgres://postgres:pass@db:5432/minishop
      REDIS_URL: redis://redis:6379
    depends_on: [db, redis]
```

## Idempotent

- Job id = `email:order:{orderId}` (BullMQ `jobId`)  
- Bảng `processed_events(id PRIMARY KEY)`  

## Kafka?

MVP: outbox + Redis/BullMQ đủ email/worker.  
Thêm Kafka khi có **consumer thứ 2** (analytics, search sync) cần retention/replay.
