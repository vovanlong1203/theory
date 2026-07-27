# 18 — Mid prep · Node.js

## Must checklist

- [ ] Express CRUD + Nest CRUD  
- [ ] Event loop / không block  
- [ ] Prisma migrate + TX trừ kho  
- [ ] Zod hoặc ValidationPipe  
- [ ] JWT + ownership  
- [ ] Unit + e2e  
- [ ] BullMQ hoặc outbox worker  
- [ ] Redis cache-aside  
- [ ] Docker + CI  

## Lịch 18 ngày

| Ngày | Việc |
|------|------|
| 1–3 | Ch.01–05 + bài 00–04 |
| 4–6 | Nest + Prisma 06–09 + bài 05–07 |
| 7–9 | Validate/Auth/Test + bài 08–10 |
| 10–12 | Jobs/Redis/Docker + bài 11–13 |
| 13–16 | Capstone 14 |
| 17–18 | PV bank + mock |

## Mock coding 60p

`POST /orders`: TX trừ kho, 409 hết hàng, không gửi mail sync, outbox/queue.

## Red flags

readFileSync · plain password · đọc-rồi-ghi stock · trả stack trace · không test.
