# 05 — Consistency & transactions

| Cần mạnh | Có thể eventual |
|----------|-----------------|
| số dư, stock checkout | feed, view count, search index |

Single DB + TX cho money path. Cross-service: outbox + idempotent consumer (không 2PC trừ khi bắt buộc).

CAP nói được: partition → chọn C hoặc A; thực tế: timeout + retry + reconciliation.

→ [06](../06-async-messaging/theory.md)
