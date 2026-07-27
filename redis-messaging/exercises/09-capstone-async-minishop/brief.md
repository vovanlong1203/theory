# Bài 09 — Capstone: MiniShop async

**Độ khó:** ★★★ · **Thời gian:** 1–2 ngày · **Lý thuyết:** 04–06, 10–12  

## Luồng mục tiêu

```text
POST /orders
  → rate limit IP (Redis)
  → DB TX: order + trừ stock + outbox
  → 201 nhanh (không gửi email sync)

Relay / Worker:
  → outbox → BullMQ (hoặc LIST) job email
  → log "SEND email order {id}"

GET /products/:id
  → cache-aside Redis; admin update → DEL

Batch (script):
  → đếm orders → ghi summary file/table
```

## Deliverables

1. `compose.yaml`: `api`, `worker`, `redis`, `db` (Postgres hoặc SQLite volume).  
2. README: chạy từ zero + lệnh demo.  
3. `my-answer.md`: sơ đồ + chỗ idempotent + vì sao **không bắt buộc Kafka** ở MVP.  
4. Demo: 1 order → thấy email log; get product 2 lần thấy HIT.

## Rubric /20

| Hạng mục | Điểm |
|----------|------|
| Compose chạy được | /3 |
| Order TX + outbox | /5 |
| Queue worker email | /4 |
| Cache + rate limit | /4 |
| Batch summary | /2 |
| Docs + sơ đồ | /2 |

## Acceptance tối thiểu

- [ ] Order không gửi mail trong request path  
- [ ] Stock trừ trong DB, không tin Redis  
- [ ] Worker xử lý được job sau khi API trả 201  

[`solution.md`](./solution.md) — khung gợi ý, không phải full repo bắt chước.
