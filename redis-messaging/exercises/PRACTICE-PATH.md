# Lộ trình thực hành 10 buổi

> Mỗi bài: copy [`_template.md`](./_template.md) → `my-answer.md` trong thư mục bài.  
> [HOC-TU-CODE](../../HOC-TU-CODE.md) — tự làm ≥25–40 phút trước khi mở `solution.md`.

## Infra dùng chung

```bash
cd redis-messaging/exercises
docker compose -f _shared/compose.redis.yaml up -d
docker compose -f _shared/compose.redis.yaml exec redis redis-cli ping   # PONG

# Bài 06 thêm:
docker compose -f _shared/compose.redpanda.yaml up -d
```

Gợi ý deps Node (tự tạo `package.json` trong từng bài): xem [`_shared/package.hint.json`](./_shared/package.hint.json).

## Lịch 10 buổi (≈ 1.5–3h/buổi)

| Buổi | Bài | Việc tay | Lý thuyết |
|------|-----|----------|-----------|
| 1 | 00 → 01 | Drills + redis-cli đủ 5 lệnh | 01–03 |
| 2 | 02 | Cache-aside product: hit/miss + invalidate | 04 |
| 3 | 03 | Rate limit 429 + lock 2 process | 05 |
| 4 | 04 | Producer + 2 worker BRPOP | 06 |
| 5 | 05 | BullMQ: fail 2 lần, succeed lần 3 | 07, 10 |
| 6 | 06 | Redpanda: topic, produce, 2 consumer cùng group | 08–09 |
| 7 | 07 | Batch 10k theo chunk + resume `.cursor` | 10 |
| 8 | 08 | Outbox TX + relay + processed | 11 |
| 9 | 09 (1/2) | Capstone: compose + placeOrder TX + cache/RL | 12 |
| 10 | 09 (2/2) | Worker email + batch summary + docs | 13–14 |

## Checklist máy

- [ ] Docker Desktop / Engine  
- [ ] Node 20+ (`node -v`)  
- [ ] `redis-cli` qua `docker exec` (không cần cài local)  
- [ ] (Bài 06) Redpanda/`rpk` trong container  

## Quy tắc tự chấm mỗi buổi

| Tiêu chí | /10 |
|----------|-----|
| Tự làm trước solution | /2 |
| Chạy được demo | /4 |
| Đúng pattern (không dùng Redis làm source of truth…) | /3 |
| Ghi 3 dòng bài học trong `my-answer.md` | /1 |
