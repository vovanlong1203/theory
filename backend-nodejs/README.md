# Backend Node.js

Backend **Node.js + TypeScript** (Express và NestJS) cho mục tiêu **mid-level**: API đúng, DB đúng, event loop hiểu, test được, Docker/CI.

> Note: [NOTES-hoc-va-khong-hoc.md](./NOTES-hoc-va-khong-hoc.md) · [SCOPE.md](./SCOPE.md)  
> Tự code: [HOC-TU-CODE.md](../HOC-TU-CODE.md)  
> Nền: [database-design](../database-design/) · [docker](../docker/) · [redis-messaging](../redis-messaging/)  
> Song song: [backend-csharp](../backend-csharp/) · [backend-java](../backend-java/)

## Lý thuyết

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [Node overview](./01-node-overview/theory.md) | runtime, npm/pnpm, project layout |
| 02 | [JS/TS essentials](./02-js-ts-essentials/theory.md) | type, module, strict TS |
| 03 | [Modules & tooling](./03-modules-npm-tooling/theory.md) | ESM/CJS, scripts, env |
| 04 | [Async & event loop](./04-async-event-loop/theory.md) | Promise, async/await, blocking |
| 05 | [HTTP & Express](./05-express-http/theory.md) | routing, middleware, REST |
| 06 | [NestJS fundamentals](./06-nestjs-fundamentals/theory.md) | module, controller, provider |
| 07 | [Config · logging · errors](./07-config-logging-errors/theory.md) | env, pino, error filter |
| 08 | [Prisma / TypeORM](./08-prisma-typeorm/theory.md) | schema, migration, quan hệ |
| 09 | [Query & transactions](./09-query-perf-transactions/theory.md) | N+1, TX, trừ kho |
| 10 | [Validation](./10-validation-dto/theory.md) | Zod / class-validator |
| 11 | [Auth JWT](./11-auth-jwt/theory.md) | passport/jwt, guard, ownership |
| 12 | [Testing](./12-testing/theory.md) | Vitest/Jest, e2e Nest |
| 13 | [Jobs & queues](./13-jobs-bullmq/theory.md) | BullMQ, outbox |
| 14 | [Caching Redis](./14-caching-redis/theory.md) | cache-aside, rate limit |
| 15 | [Architecture](./15-architecture/theory.md) | layered, Nest modules |
| 16 | [Docker & CI](./16-docker-cicd/theory.md) | multi-stage, Actions |
| 17 | [Interview Q&A](./17-interview-qa/theory.md) | PV mid · [bank](./17-interview-qa/full-question-bank.md) |
| 18 | [Mid prep](./18-mid-level-prep/theory.md) | lộ trình + mock |

## Thực hành

[`exercises/`](./exercises/README.md) · [`PRACTICE-PATH.md`](./exercises/PRACTICE-PATH.md)

```bash
node -v && npm -v   # Node 20+ LTS
cd backend-nodejs/exercises
```

## Tiến độ (4–6 tuần)

| Tuần | Việc |
|------|------|
| 1 | Ch.01–05 + bài 00–04 |
| 2 | Ch.06–09 + bài 05–07 |
| 3 | Ch.10–12 + bài 08–10 |
| 4 | Ch.13–16 + bài 11–13 |
| 5–6 | Capstone 14 + PV 17–18 |
