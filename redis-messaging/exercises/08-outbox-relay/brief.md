# Bài 08 — Outbox + relay

**Độ khó:** ★★★ · **Thời gian:** 90–120 phút · **Lý thuyết:** 11  

## Schema (SQLite/`better-sqlite3` hoặc Postgres)

- `orders(id, total, …)`  
- `outbox(id, payload, published_at NULL)`  
- `processed(id)` — phía consumer  

## Luồng

1. `placeOrder(id, total)`: **một TX** insert `orders` + `outbox`.  
2. **Relay** (interval hoặc loop): đọc outbox chưa publish → `LPUSH events` (Redis) hoặc log `PUBLISH` → set `published_at`.  
3. **Consumer:** đọc queue → nếu `id` chưa trong `processed` thì xử lý + insert `processed`.  
4. Demo: `placeOrder` rồi **tắt relay** — outbox còn row; bật lại relay → publish.  
5. Chạy consumer 2 lần cùng message → lần 2 no-op (idempotent).

## Acceptance

- [ ] Order + outbox cùng TX  
- [ ] Relay resume sau restart  
- [ ] Consumer idempotent  
- [ ] `my-answer.md`: sơ đồ 5–7 hộp  

[`solution.md`](./solution.md)
