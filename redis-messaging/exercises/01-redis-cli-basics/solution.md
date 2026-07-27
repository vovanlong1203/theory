# Đáp án 01

```text
SET product:1 '{"name":"Ao"}' EX 30
GET product:1
TTL product:1

HSET user:1 name Lan email a@b.c
HGETALL user:1

LPUSH email:q m1 m2 m3
LRANGE email:q 0 -1
RPOP email:q

ZADD leaderboard 10 alice 20 bob 15 carol
ZREVRANGE leaderboard 0 1 WITHSCORES

DEL views:home
INCR views:home
INCR views:home
INCR views:home
GET views:home
```

Gợi ý: `FLUSHDB` chỉ trên Redis lab local khi cần reset.
