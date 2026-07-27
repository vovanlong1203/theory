# 01 — Async overview: khi nào tách khỏi request

## 1. Sync vs async

**Sync (trong HTTP request):** user bấm → server làm hết → trả kết quả.  
Phù hợp: đọc DB, validate, trừ kho + tạo order (cần trả lời ngay).

**Async (nền):** nhận việc → ghi queue/DB → trả “đã nhận” → worker xử lý sau.  
Phù hợp: gửi email, resize ảnh, index search, báo cáo, webhook gọi chậm.

```text
Client → API ─(nhanh)─→ 202 Accepted + jobId
              └─ push queue → Worker → email/SMS/…
```

---

## 2. Vì sao cần

| Vấn đề sync | Async giúp |
|-------------|------------|
| Request 30s gửi mail | API < 200ms |
| Spike traffic | Buffer bằng queue |
| Fail tạm thời | Retry worker |
| Nhiều bước độc lập | Song song consumer |

---

## 3. Ba họ công cụ (preview)

| Họ | Ví dụ | Việc |
|----|-------|------|
| **Cache / tốc độ** | Redis | Đọc nóng, session, lock |
| **Task queue** | RabbitMQ, SQS, Redis+BullMQ | Việc làm nền, retry |
| **Event log / stream** | Kafka | Nhiều consumer, replay |

---

## 4. Rule thiết kế

1. User-facing path giữ **ngắn + đúng** (DB transaction).  
2. Side-effect chậm → queue + **idempotency**.  
3. Đừng nhét Kafka chỉ vì “nghe xịn”.  

---

## Checklist

- [ ] Nêu 3 việc nên async trong MiniShop  
- [ ] Phân biệt cache vs queue vs log  

→ [02 — Redis fundamentals](../02-redis-fundamentals/theory.md)
