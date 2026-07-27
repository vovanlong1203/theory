# Note — Nên học / Không học (Backend Node.js)

> Doanh nghiệp cần: **API TypeScript ổn định**, **hiểu event loop**, **ORM không N+1**, **JWT + test**, **worker BullMQ**. Không cần viết framework từ zero.

---

## Nên học

| Nội dung | Vì sao |
|----------|--------|
| TypeScript strict + ESM | Code base mới mặc định |
| Event loop, blocking CPU, `worker_threads` ý | Debug treo / chậm |
| Express **và** NestJS | Startup dùng Express; enterprise/US hay Nest |
| Middleware pipeline, error handler | Mọi API |
| Prisma (ưu tiên) hoặc TypeORM | Migration + type-safe query |
| Transaction + chống oversell | Checkout |
| Zod / class-validator | Validate input |
| JWT + refresh ý + ownership | Auth chuẩn |
| Vitest/Jest + e2e | Mid bắt buộc |
| BullMQ + outbox | Nối [redis-messaging](../redis-messaging/) |
| Redis cache-aside | Performance |
| Dockerfile multi-stage + CI | Deploy |

---

## Không học sớm

| Nội dung | Lý do |
|----------|--------|
| Tự viết HTTP server từ `net` | Dùng Express/Nest |
| GraphQL + gRPC + tRPC cùng lúc | Chọn REST trước |
| Microservices + Nest + Kafka full day 1 | Monolith modular trước |
| Deno/Bun war | Node LTS đủ mid |
| Mọi ORMs (Sequelize, Knex, Drizzle…) | Một ORM chính + biết raw SQL |
| Cluster module sâu | PM2/K8s scale process |

---

## Thứ tự

```text
TS + async/event loop
  → Express REST
  → Nest (module/DI)
  → Prisma + TX
  → Auth / validate / test
  → BullMQ + Redis
  → Docker/CI
```

## So với C# / Java

| | Node | C# | Java |
|---|------|-----|------|
| DI | Nest built-in / thủ công Express | Built-in | Spring |
| ORM phổ biến | Prisma / TypeORM | EF Core | JPA/Hibernate |
| Job | BullMQ | BackgroundService / Hangfire | @Async / Spring Batch |
| Thị trường | Startup, fullstack, US | JP + enterprise | Enterprise, banking, JP |
