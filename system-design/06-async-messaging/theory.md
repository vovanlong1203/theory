# 06 — Async messaging

Queue (BullMQ/SQS): email, resize, webhook. Kafka: nhiều consumer, replay, event log.

**Outbox** khi DB + publish. **Idempotent** consumer. Saga/compensation khi multi-step (đặt hàng → trừ tiền → hoàn nếu fail).

Không Kafka hóa mọi thứ — 1 queue đủ MVP.

→ [07](../07-storage-choices/theory.md)
