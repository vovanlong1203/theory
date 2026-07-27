# 04 — Scale building blocks

```text
Client → CDN → LB → App (stateless) → Cache → DB
                              ↘ Queue → Workers
```

| Thành phần | Khi nào |
|------------|---------|
| CDN | static, ảnh |
| LB | nhiều app instance |
| Cache | đọc nhiều, stale OK ngắn |
| Read replica | đọc >> ghi |
| Shard | 1 DB không đủ |
| Queue | việc chậm / làm mượt peak |

App stateless → scale ngang.

→ [05](../05-consistency-transactions/theory.md)
