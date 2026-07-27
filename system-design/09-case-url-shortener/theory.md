# 09 — Case: URL shortener

**YC:** tạo short code, redirect nhanh, analytics click optional.

**API:** `POST /urls`, `GET /{code}` 302.

**Data:** `code` PK, `long_url`, `user_id`, `created_at`. Generate: counter + base62 **hoặc** hash + collision retry.

**Scale:** cache `code→url` Redis; DB shard theo code range; CDN ít dùng cho 302 động.

**Trade-off:** code đoán được vs random; custom alias unique.

→ [10](../10-case-news-feed/theory.md)
