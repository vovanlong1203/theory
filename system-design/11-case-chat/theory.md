# 11 — Case: Chat

**YC:** 1-1 / group, realtime, history, unread.

**Realtime:** WebSocket gateway + sticky hoặc pub/sub Redis.  
**Storage:** message table `(conversation_id, created_at, id)` partition theo thời gian.  
**Fanout group lớn:** không push từng user sync — queue + presence service.

Order message: snowflake id / `(timestamp, server_id)`. Delivery: at-least-once + client dedupe.

→ [12](../12-case-ecommerce/theory.md)
