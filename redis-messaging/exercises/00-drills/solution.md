# Đáp án 00

1. Email xác nhận đơn, resize ảnh SP, sync search/index, webhook thanh toán, generate invoice PDF.  
2. Redis: memory, latency thấp, TTL/eviction — **cache/state tạm**. Postgres: durable, quan hệ, ACID TX — **source of truth**.  
3. Queue: task 1 lần, ack/xóa, worker competing. Kafka: append log + retention, nhiều consumer group, replay theo offset.  
4. Idempotency key / bảng `processed_events(event_id)` / unique constraint trên side-effect.  
5. Stale + race: hai request cùng thấy stock > 0; trừ kho phải nằm trong **DB transaction** (`UPDATE … WHERE stock >= qty`).
