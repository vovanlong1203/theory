# Redis · Message Queue · Kafka · Batch

Học hệ **async / cache / queue** sau khi đã có DB + Docker. Mục tiêu mid: biết **khi nào dùng gì**, pattern đúng (cache-aside, worker, consumer group, outbox), tự chạy lab bằng Compose.

> Note: [NOTES-hoc-va-khong-hoc.md](./NOTES-hoc-va-khong-hoc.md) · [SCOPE.md](./SCOPE.md)  
> Tự code: [HOC-TU-CODE.md](../HOC-TU-CODE.md)  
> Nền: [database-design](../database-design/) · [docker](../docker/) · [devops](../devops/)

## Lý thuyết

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [Async overview](./01-async-overview/theory.md) | Sync vs async, khi nào tách |
| 02 | [Redis fundamentals](./02-redis-fundamentals/theory.md) | In-memory, TTL, persistence ý |
| 03 | [Redis data structures](./03-redis-data-structures/theory.md) | string, hash, list, set, zset, stream |
| 04 | [Cache patterns](./04-redis-cache-patterns/theory.md) | cache-aside, stampede, invalidation |
| 05 | [Redis app patterns](./05-redis-app-patterns/theory.md) | session, rate limit, lock, pub/sub, geo |
| 06 | [Message queue concepts](./06-message-queue-concepts/theory.md) | producer, consumer, ack, DLQ |
| 07 | [RabbitMQ / SQS](./07-queue-rabbitmq-sqs/theory.md) | Queue cổ điển, at-least-once |
| 08 | [Kafka fundamentals](./08-kafka-fundamentals/theory.md) | topic, partition, offset, log |
| 09 | [Kafka producers/consumers](./09-kafka-producers-consumers/theory.md) | consumer group, idempotence |
| 10 | [Batch & workers](./10-batch-workers/theory.md) | cron, job queue, BullMQ |
| 11 | [Outbox · idempotency · saga](./11-outbox-idempotency-saga/theory.md) | nối DB + queue |
| 12 | [Chọn stack](./12-choosing-stack/theory.md) | Redis vs RQ vs Kafka |
| 13 | [Interview Q&A](./13-interview-qa/theory.md) | PV mid |
| 14 | [Mid prep](./14-mid-level-prep/theory.md) | lộ trình + mock |

## Thực hành

[`exercises/`](./exercises/README.md) · lịch: [`exercises/PRACTICE-PATH.md`](./exercises/PRACTICE-PATH.md) · infra: [`exercises/_shared/`](./exercises/_shared/)

```bash
cd redis-messaging/exercises
docker compose -f _shared/compose.redis.yaml up -d
# bắt đầu bài 00 → 01
```

## Tiến độ

| Tuần | Việc |
|------|------|
| 1 | Ch.01–05 + bài Redis 00–03 |
| 2 | Ch.06–07, 10 + bài queue/worker 04–05, 07 |
| 3 | Ch.08–09, 11–12 + Kafka/outbox 06, 08 |
| 4 | Capstone 09 + PV 13–14 |

**Tiếp theo:** [backend-csharp/](../backend-csharp/) — ASP.NET Core · EF Core · JWT · test · Docker.
