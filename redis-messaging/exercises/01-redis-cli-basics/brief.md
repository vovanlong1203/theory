# Bài 01 — redis-cli

**Độ khó:** ★☆☆ · **Thời gian:** 30–45 phút · **Lý thuyết:** 02–03  

## Setup

```bash
cd redis-messaging/exercises
docker compose -f _shared/compose.redis.yaml up -d
docker compose -f _shared/compose.redis.yaml exec redis redis-cli
```

## Việc phải làm

Ghi **lệnh thật** vào `my-answer.md` (copy paste từ terminal):

1. `SET`/`GET` string có `EX 30`, xem `TTL` (hoặc `PTTL`).  
2. `HSET` user hash ≥2 field, `HGETALL`.  
3. `LPUSH` ≥3 phần tử vào 1 list, `LRANGE 0 -1`, rồi `RPOP` một phần tử.  
4. `ZADD` ≥3 member+score, `ZREVRANGE 0 1 WITHSCORES`.  
5. `INCR` một counter 3 lần — kết quả cuối = 3 (hoặc giải thích nếu key cũ còn).

## Acceptance

- [ ] 5 nhóm lệnh chạy được  
- [ ] Biết list dùng queue thô (`LPUSH`/`RPOP` hoặc `RPUSH`/`LPOP`)  

[`solution.md`](./solution.md)
