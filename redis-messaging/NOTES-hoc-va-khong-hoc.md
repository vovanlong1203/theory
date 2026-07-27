# Note — Nên học / Không học (Redis · Queue · Kafka · Batch)

> Doanh nghiệp cần: **cache đúng**, **job/queue xử lý nền**, hiểu **Kafka khi event stream** — không cần thành Kafka SRE ngày đầu.

---

## Nên học

| Nội dung | Vì sao |
|----------|--------|
| Redis: string/hash/list/zset + TTL | Cache, session, counter |
| Cache-aside + invalidation + stampede | Tránh bug stale / đập DB |
| Rate limit, distributed lock (đúng mức) | API thật |
| Queue: produce → consume → ack → retry → DLQ | Email, image, webhook |
| Job library (BullMQ / Sidekiq-like) | Worker Node phổ biến |
| Kafka: topic, partition, consumer group, offset | Event log, nhiều consumer |
| Batch / cron worker | Báo cáo, sync, cleanup |
| Outbox + idempotency | Không mất / không double event |
| Chọn Redis vs Rabbit vs Kafka | Trả lời PV + design |

---

## Không học sớm

| Nội dung | Lý do |
|----------|--------|
| Redis Cluster / Cluster bus sâu | Ops; managed Redis đủ lúc đầu |
| Kafka MirrorMaker, tiered storage, KRaft admin sâu | Platform |
| Tự build broker | Dùng managed/Bitnami compose |
| Exactly-once “thần thánh” mọi nơi | Thực tế: at-least-once + idempotent |
| Flink/Spark streaming full | Data eng — lộ trình riêng |
| Mọi broker (Pulsar, NATS, ActiveMQ…) cùng lúc | Chọn 1 queue + Kafka ý tưởng |
| Redis làm primary DB nghiệp vụ phức tạp | DB vẫn Postgres/MySQL |

---

## Thứ tự

```text
DB vững (transaction, outbox ý)
  → Redis cache/session
  → Queue + worker
  → Kafka khi cần log/event nhiều consumer
  → Batch jobs
```
