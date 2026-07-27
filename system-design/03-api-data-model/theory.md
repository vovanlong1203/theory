# 03 — API & data model

REST rõ status; idempotency key cho POST tiền. Schema: primary access pattern trước (không normalize đẹp rồi mới nghĩ query).

```text
POST /v1/urls { longUrl } → { code }
GET  /{code} → 302 Location
```

Index theo query: `WHERE user_id=? ORDER BY created_at DESC` → `(user_id, created_at DESC)`.

→ [04](../04-scale-building-blocks/theory.md)
