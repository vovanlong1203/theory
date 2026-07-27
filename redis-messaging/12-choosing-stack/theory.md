# 12 — Chọn Redis vs Queue vs Kafka vs Batch

## Ma trận nhanh

| Nhu cầu | Chọn |
|---------|------|
| Đọc nóng, session, rate limit | **Redis** |
| Việc nền + retry (email, PDF) | **BullMQ / Rabbit / SQS** |
| Nhiều service consume cùng event, replay | **Kafka** |
| Job định kỳ / ETL chunk | **Cron + worker / batch** |
| Tiền / stock consistency | **DB transaction** (+ outbox nếu cần event) |

---

## MiniShop gợi ý

```text
Postgres     → source of truth
Redis        → cache product, session, rate limit
BullMQ       → email, resize ảnh
(Kafka)      → khi có analytics + search indexer + nhiều team
Batch cron   → báo cáo ngày
```

Đừng: Kafka chỉ để gửi email.

---

## Câu trả lời PV mẫu

> “Em dùng Postgres cho consistency, Redis cache-aside TTL, queue cho side-effect chậm với retry/DLQ. Kafka khi cần event log nhiều consumer và retention. Mọi publish sau DB đi outbox + consumer idempotent.”

→ [13 — Interview](../13-interview-qa/theory.md)
