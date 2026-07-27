# 03 — Redis data structures

Chọn cấu trúc đúng = nửa bài toán.

| Cấu trúc | Lệnh chính | Use case |
|----------|------------|----------|
| **STRING** | `SET` `GET` `INCR` | Cache JSON, counter |
| **HASH** | `HSET` `HGET` `HGETALL` | Object field (user profile cache) |
| **LIST** | `LPUSH` `RPOP` `LRANGE` | Queue đơn giản, timeline gần |
| **SET** | `SADD` `SISMEMBER` `SMEMBERS` | Tag, unique, like-set |
| **ZSET** | `ZADD` `ZRANGE` `ZINCRBY` | Leaderboard, delay score |
| **STREAM** | `XADD` `XREADGROUP` | Log nhẹ / consumer group kiểu Kafka-lite |
| **GEO** | `GEOADD` `GEOSEARCH` | Tài xế gần (GoRide) |

---

## Ví dụ

```text
# counter
INCR views:product:1

# hash
HSET user:42 name Lan email lan@mail.com
HGET user:42 email

# list queue
LPUSH email:queue '{"to":"a@b.c","template":"welcome"}'
BRPOP email:queue 5

# zset leaderboard
ZADD game:scores 100 alice 250 bob
ZREVRANGE game:scores 0 9 WITHSCORES
```

---

## Khi nào không nhét Redis

Quan hệ phức tạp, join, constraint tiền → **Postgres/MySQL** vẫn primary.  
Redis bổ trợ, không thay ERD.

---

## Checklist

- [ ] Map 1 use case → 1 cấu trúc  
- [ ] Biết LIST làm queue đơn giản  

→ [04 — Cache patterns](../04-redis-cache-patterns/theory.md)
