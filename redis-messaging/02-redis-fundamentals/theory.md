# 02 — Redis fundamentals

Redis = **in-memory** data store (cũng có persistence). Cực nhanh cho key-value và cấu trúc sẵn.

---

## 1. Chạy nhanh (Docker)

```bash
docker run --name redis -d -p 6379:6379 redis:7-alpine
docker exec -it redis redis-cli
```

```text
SET hello world
GET hello
DEL hello
PING
```

---

## 2. Key design

```text
product:{id}           → cache 1 SP
session:{token}        → session user
cart:{userId}          → giỏ
ratelimit:{ip}:{minute}
lock:order:{orderId}
```

Convention: `domain:id:field`, tránh key quá dài / quá ngắn dễ đụng.

---

## 3. TTL

```text
SET product:1 '{"name":"Áo"}' EX 60
TTL product:1
EXPIRE product:1 120
```

Cache **phải** nghĩ TTL hoặc invalidate — không để key sống mãi (trừ session có chủ đích).

---

## 4. Persistence (đủ biết)

| Mode | Ý |
|------|---|
| **RDB** | Snapshot định kỳ |
| **AOF** | Ghi log lệnh |

Cache thuần: mất data chấp nhận được.  
Queue/session quan trọng: cấu hình persistence / Redis managed.

---

## 5. Single-threaded mindset

Redis xử lý lệnh tuần tự (rất nhanh).  
`KEYS *` trên prod = nguy hiểm (block). Dùng `SCAN`.

---

## Checklist

- [ ] SET/GET/DEL/EXPIRE  
- [ ] Đặt tên key có namespace  
- [ ] Không KEYS trên prod  

→ [03 — Data structures](../03-redis-data-structures/theory.md)
