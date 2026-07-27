# Bài 15 — Capstone: MiniShop API (.NET)

**★★★** · 2–3 ngày · Lý thuyết 15–18

## Phạm vi

API thương mại tối thiểu, production-minded:

```text
Auth: register/login JWT
Catalog: CRUD products (admin write)
Orders: place order (TX + trừ kho an toàn) + list của tôi
Cache: GET product cache-aside Redis + invalidate
Async: outbox → BackgroundService “email” log
Ops: Compose (api, db, redis, optional worker) + Dockerfile + README
Test: ≥3 unit + ≥2 integration
```

## Deliverables

1. Solution nhiều project (Api / Application hoặc Domain / Infrastructure / Tests) — layered **hoặc** vertical slice, nhất quán.  
2. `compose.yaml` lên bằng 1 lệnh.  
3. README: cách chạy, ERD ngắn, quyết định kiến trúc + **1 trade-off**.  
4. `my-answer.md`: sơ đồ request place-order; chỗ idempotent; chỗ không dùng Kafka.  
5. CI xanh (ít nhất `dotnet test`).

## Rubric /25

| Hạng mục | Điểm |
|----------|------|
| Architecture + DI lifetime | /4 |
| EF: migration, projection, TX trừ kho | /5 |
| Auth JWT + ownership | /4 |
| Validation + ProblemDetails | /3 |
| Outbox + BackgroundService | /3 |
| Redis cache | /2 |
| Docker Compose + Dockerfile | /2 |
| Tests | /2 |

## Acceptance tối thiểu

- [ ] Place order không gửi mail sync trong request  
- [ ] Stock không âm dưới race  
- [ ] Customer không xem order người khác  
- [ ] Compose từ zero → demo curl trong README  

[`solution.md`](./solution.md) — khung gợi ý, không phải full repo để copy.
