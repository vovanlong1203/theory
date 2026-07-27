# 12 — Case: E-commerce checkout

**YC:** cart → order → payment → email; không oversell.

**Path đồng bộ:** validate + TX trừ stock + tạo order (+ outbox).  
**Path async:** email, loyalty, search index, invoice PDF.

Payment: idempotency key; webhook verify signature; trạng thái order state machine.

Cache catalog; **không** cache stock chân lý.

→ [13](../13-case-rate-limiter/theory.md)
