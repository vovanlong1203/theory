# 08 — Patterns hay dùng

| Pattern | Ý |
|---------|---|
| Cache-aside | đọc cache → miss DB → set |
| CQRS lite | model đọc khác model ghi (feed) |
| CDN + signed URL | media |
| Idempotency key | thanh toán |
| Rate limit | token bucket / fixed window Redis |
| Circuit breaker | gọi service ngoài |
| Bulkhead | tách pool tài nguyên |
| Fan-out on write/read | feed |

→ [09](../09-case-url-shortener/theory.md)
