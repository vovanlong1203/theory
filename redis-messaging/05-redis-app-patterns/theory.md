# 05 — Redis app patterns (ngoài cache)

## 1. Session store

```text
SET session:{sid} '{"userId":42}' EX 86400
```

Cookie chỉ giữ `sid` (HttpOnly). Scale nhiều API node — session tập trung Redis.

---

## 2. Rate limiting (fixed window đơn giản)

```text
INCR ratelimit:{ip}:{yyyyMMddHHmm}
EXPIRE ratelimit:{ip}:{yyyyMMddHHmm} 60
# nếu > N → 429
```

Sliding window / token bucket chính xác hơn — biết có; fixed window đủ học.

---

## 3. Distributed lock (cẩn thận)

```text
SET lock:order:99 workerA NX EX 30
# làm việc
DEL lock:order:99   # tốt hơn: chỉ xóa nếu value vẫn là workerA (Lua)
```

Dùng khi cần tránh hai worker cùng xử lý 1 resource.  
Không thay DB transaction cho trừ kho.

---

## 4. Pub/Sub

```text
SUBSCRIBE channel:orders
PUBLISH channel:orders '{"id":1}'
```

Fire-and-forget — **không** lưu lịch sử. Realtime notification nhẹ.  
Cần durable → Stream / Kafka / queue.

---

## 5. Geo

```text
GEOADD drivers 105.85 21.02 driver:1
GEOSEARCH drivers FROMLONLAT 105.85 21.02 BYRADIUS 3 km
```

---

## 6. Redis Streams (preview)

`XADD` / consumer group — queue bền hơn LIST, nhẹ hơn Kafka. Phù hợp team nhỏ.

---

## Checklist

- [ ] Session + rate limit + lock use case  
- [ ] Pub/Sub ≠ durable queue  

→ [06 — Message queue concepts](../06-message-queue-concepts/theory.md)
