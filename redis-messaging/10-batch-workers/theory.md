# 10 — Batch jobs & workers

## 1. Hai kiểu

| Kiểu | Ví dụ | Trigger |
|------|-------|---------|
| **Online async** | Gửi email sau signup | Queue ngay khi event |
| **Batch** | Đối soát cuối ngày, cleanup, ETL | Cron / schedule |

---

## 2. Worker process

```text
API (web)  ≠  Worker (background)
```

Compose:

```yaml
services:
  api:
    build: .
    command: npm run start
  worker:
    build: .
    command: npm run worker
    depends_on: [redis, db]
```

Cùng codebase, khác entrypoint.

---

## 3. Cron

- `node-cron` trong process (đơn giản, rủi 2 instance chạy trùng)  
- K8s CronJob  
- Queue delayed job (BullMQ repeatable)  

Trùng schedule → **distributed lock** hoặc leader election / unique job id.

---

## 4. Batch tốt

1. Xử lý theo **chunk** (1000 rows), không load 10M vào RAM.  
2. Idempotent / checkpoint (lưu `last_id`).  
3. Timeout + retry từng chunk.  
4. Metric: processed, failed, duration.  

```text
SELECT * FROM events WHERE id > :cursor ORDER BY id LIMIT 1000
→ process → save cursor
```

---

## 5. Ví dụ MiniShop batch

- Mỗi đêm: aggregate doanh thu → bảng summary  
- Mỗi giờ: xóa cart bỏ > 30 ngày  
- Export CSV đơn hàng tháng → object storage  

---

## Checklist

- [ ] Tách worker service  
- [ ] Batch có cursor/chunk  
- [ ] Cron tránh double-run  

→ [11 — Outbox & saga](../11-outbox-idempotency-saga/theory.md)
