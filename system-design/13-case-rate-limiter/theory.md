# 13 — Case: Rate limiter

**YC:** N req / user / window; API gateway hoặc middleware.

| Thuật toán | Ý |
|------------|---|
| Fixed window | đơn giản, burst biên cửa sổ |
| Sliding window | mượt hơn |
| Token bucket | cho phép burst có kiểm soát |

Redis: `INCR` + `EXPIRE` hoặc ZSET timestamp. Trả `429` + `Retry-After`. Distributed: Redis shared (không memory local khi multi-instance).

→ [14](../14-interview-qa/theory.md)
