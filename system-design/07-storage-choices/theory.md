# 07 — Storage choices

| Data | Chọn |
|------|------|
| Quan hệ, TX | Postgres/MySQL |
| Session/cache/leaderboard | Redis |
| Object ảnh/video | S3/blob |
| Search | OpenSearch/ES (hoặc Postgres FTS đầu) |
| Time-series metrics | Prometheus/Victoria |
| Analytics lớn | warehouse (biết tên) |

Một source of truth; cache/search là **derived**.

→ [08](../08-common-patterns/theory.md)
