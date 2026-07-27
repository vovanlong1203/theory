# 14 — Mid prep · Redis / Queue / Kafka / Batch

## Must checklist

- [ ] Cache-aside + invalidate  
- [ ] TTL + tránh stampede (nói được)  
- [ ] Rate limit hoặc lock demo  
- [ ] Worker + retry  
- [ ] Kafka partition/group  
- [ ] Outbox + idempotency  
- [ ] Chọn tool theo use case  

## Lịch 12 ngày

| Ngày | Việc |
|------|------|
| 1–4 | Redis theory + bài 00–03 |
| 5–7 | Queue/worker + bài 04–05, 07 |
| 8–9 | Kafka + bài 06 |
| 10 | Outbox bài 08 |
| 11 | Capstone 09 |
| 12 | Ôn PV + mock |

## Mock 45p

Thiết kế: Place order → email + trừ điểm loyalty + sync search.  
Expect: TX DB, outbox, queue/Kafka, idempotent consumers, Redis cache product.

Red flags: Kafka cho mọi thứ; cache stock; không idempotent; dual-write không outbox.
