# Bài 12 — BackgroundService + Outbox

**★★★** · ~2 giờ · Lý thuyết 13 · Nối [redis-messaging](../../../redis-messaging/)

## Yêu cầu

1. Bảng `outbox_messages` (Id, Type, Payload, CreatedAt, PublishedAt nullable).  
2. `POST /orders` (hoặc place order): **cùng transaction** insert order + outbox `OrderPlaced`.  
3. `BackgroundService OutboxRelay`:  
   - `IServiceScopeFactory` tạo scope  
   - Poll unpublished → “publish” (log hoặc LPUSH Redis) → set PublishedAt  
   - try/catch: lỗi 1 vòng **không** chết service  
   - tôn trọng `CancellationToken`  
4. Consumer/handler idempotent: bảng `processed_events` — xử lý trùng bỏ qua.  
5. Demo: place order → tắt relay (stop app) → outbox còn row; bật lại → publish.  
6. `my-answer.md`: dual-write là gì; vì sao BackgroundService không inject DbContext scoped trực tiếp vào constructor.

## Acceptance

- [ ] Order + outbox cùng TX  
- [ ] Relay resume sau restart  
- [ ] Scope + catch + ct  
- [ ] Idempotent skip duplicate  

[`solution.md`](./solution.md)
