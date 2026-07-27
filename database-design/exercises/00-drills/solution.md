# Đáp án ngắn — Drills

## 1 — Unique partial

```sql
CREATE UNIQUE INDEX ux_coupons_code_active
ON coupons(code) WHERE status = 'active';
```

## 2 — Junction có thuộc tính

`enrollments(user_id, course_id, enrolled_at, progress_pct, certificate_url)`  
PK: `(user_id, course_id)` hoặc `id` + `UNIQUE(user_id, course_id)`.

## 3 — Snapshot

Sai nếu chỉ đọc `products.price`. Cần `order_items.unit_price` (và thường `product_name`) snapshot lúc đặt.

## 4 — Leftmost prefix

Index `(shop_id, created_at)` **không** hỗ trợ tốt filter chỉ `created_at`.  
Nếu query chính theo ngày global: index `(created_at)` hoặc `(created_at, shop_id)`.

## 5 — Like an toàn

```text
BEGIN
  INSERT INTO likes(user_id, post_id)  -- PK chặn trùng
  UPDATE posts SET like_count = like_count + 1 WHERE id = ?
COMMIT
```

Conflict insert → không tăng count.

## 6 — Polymorphic

Cách sạch cho team nhỏ: `task_attachments` + `comment_attachments` (FK thật).  
Cách linh hoạt: `attachments(target_type, target_id)` — yếu integrity.

## 7 — Soft delete

Không CASCADE xóa cứng. `order_items.product_id` giữ FK; catalog: `WHERE deleted_at IS NULL`.  
Product đã bán không hard delete.

## 8 — Webhook idempotent

```sql
processed_webhook_events(event_id PRIMARY KEY, processed_at)
```

```text
INSERT event_id ON CONFLICT DO NOTHING → nếu insert được mới cộng tiền
```

## 9 — Tenant footgun

- Mọi bảng có `tenant_id`
- Postgres RLS policy
- API layer bắt buộc `tenant_id` từ auth context, không nhận từ client tùy ý
- Test integration: cross-tenant phải 404

## 10 — Notification store

Đọc page theo user rất nóng: **Redis list/ZSET per user** cho recent + Postgres/Cassandra lưu bền.  
Postgres only ổn ở quy mô nhỏ; 1M×500 khiến list query nặng nếu không index `(user_id, created_at DESC)` và archive.
