# 08 — Schema Patterns (Mẫu thiết kế thực tế)

Sau khi nắm chuẩn hóa & quan hệ, bạn cần các **pattern** hay gặp trong app production. Đây là “từ vựng” khi đọc schema thật.

---

## 1. Soft Delete

Không `DELETE` cứng; đánh dấu đã xóa.

```sql
deleted_at TIMESTAMPTZ NULL  -- NULL = còn sống
-- hoặc
is_deleted BOOLEAN NOT NULL DEFAULT false
```

| Ưu | Nhược |
|----|-------|
| Khôi phục được; giữ lịch sử FK | Mọi query phải lọc `deleted_at IS NULL` |
| An toàn hơn xóa nhầm | Unique constraint phức tạp hơn (`email` của user đã xóa) |

**UNIQUE với soft delete (Postgres ý tưởng):**

```sql
CREATE UNIQUE INDEX ux_users_email_active
  ON users (email)
  WHERE deleted_at IS NULL;
```

---

## 2. Timestamps & Audit columns

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
-- đôi khi:
created_by BIGINT,
updated_by BIGINT
```

`updated_at` thường do app hoặc trigger cập nhật.

---

## 3. Status / State machine

Cột status + luật chuyển trạng thái ở app (hoặc bảng lịch sử).

```sql
status VARCHAR(20) NOT NULL
-- pending → paid → shipped
-- pending → cancelled
```

Nên:

- `CHECK` hoặc enum cho tập giá trị  
- Bảng `order_status_history(order_id, from_status, to_status, at, by_user)` nếu cần audit  

Tránh nhồi nhiều cờ boolean xung đột (`is_paid`, `is_shipped`, `is_cancelled`) khó suy luận.

---

## 4. Money — tiền tệ

```sql
-- Tốt: số thập phân chính xác
amount DECIMAL(12, 2) NOT NULL
currency CHAR(3) NOT NULL  -- 'VND', 'USD'
```

Tránh `FLOAT`/`REAL` cho tiền.

Một số hệ lưu **integer cents** (`amount_cents BIGINT`) để tránh thập phân — cũng hợp lệ nếu nhất quán.

---

## 5. Snapshot trên chứng từ

Đã nhắc ở normalization: copy giá trị tại thời điểm phát sinh.

```sql
order_items (
  product_id,          -- reference
  product_name,        -- snapshot (optional nhưng hữu ích)
  unit_price,          -- snapshot bắt buộc
  quantity
)
```

Source of truth lịch sử đơn = chứng từ, không phải catalog hiện tại.

---

## 6. Optimistic Locking (`version`)

```sql
version INT NOT NULL DEFAULT 1
```

```sql
UPDATE products
SET stock = stock - 1, version = version + 1
WHERE id = 10 AND version = :old_version;
```

0 hàng cập nhật → ai đó đã sửa trước → app reload/retry.

---

## 7. Idempotency Key

Cho API thanh toán, webhook, tạo order từ client retry.

```sql
CREATE TABLE processed_events (
  event_id VARCHAR(100) PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Hoặc unique trên nghiệp vụ: `UNIQUE (user_id, client_request_id)`.

---

## 8. Outbox Pattern (gửi event tin cậy)

Khi phải: ghi DB **và** publish message (Kafka/queue).

Không làm: `COMMIT` rồi mới publish — có thể mất message.  
Không làm: publish rồi mới `COMMIT` — có thể gửi假 / orphan.

**Outbox:**

```sql
CREATE TABLE outbox (
  id           BIGSERIAL PRIMARY KEY,
  aggregate_id BIGINT NOT NULL,
  event_type   VARCHAR(100) NOT NULL,
  payload      JSONB NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at TIMESTAMPTZ
);
```

Trong **cùng transaction** với nghiệp vụ: insert outbox. Worker đọc outbox → publish → đánh dấu `published_at`.

---

## 9. Event / Audit Log table

```sql
CREATE TABLE audit_logs (
  id         BIGSERIAL PRIMARY KEY,
  actor_id   BIGINT,
  action     VARCHAR(50) NOT NULL,
  entity     VARCHAR(50) NOT NULL,
  entity_id  BIGINT NOT NULL,
  before     JSONB,
  after      JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Append-mostly; ít update. Phù hợp truy vết, không thay thế bảng chính.

---

## 10. EAV — thận trọng

Entity–Attribute–Value:

```
attributes(id, name)
product_attribute_values(product_id, attribute_id, value_text)
```

Linh hoạt như “custom fields”, nhưng:

- Khó constraint kiểu dữ liệu  
- Query chậm / phức tạp  
- Dễ thành “database trong database”

Chỉ dùng khi thuộc tính thật sự động và thưa. Cân nhắc `JSONB` có kiểm soát ở Postgres thay vì EAV đầy đủ.

---

## 11. JSONB cột (Postgres) — linh hoạt có biên

```sql
metadata JSONB NOT NULL DEFAULT '{}'::jsonb
```

Hợp: thuộc tính phụ, payload webhook, settings thưa.  
Không hợp: nhồi toàn bộ mô hình nghiệp vụ cốt lõi vào một JSON → mất quan hệ & constraint.

Index được (GIN) khi cần filter theo key — học thêm khi practice.

---

## 12. Hierarchical data — các hướng

| Cách | Ý tưởng | Trade-off |
|------|---------|-----------|
| Adjacency list | `parent_id` | Đơn giản; query cây cần recursive |
| Path enumeration | `path = '10/20/30'` | Query subtree bằng `LIKE '10/20/%'` |
| Closure table | bảng mọi cặp tổ tiên–con cháu | Mạnh khi đọc cây nhiều; ghi phức tạp hơn |

Với MiniShop categories: adjacency list thường đủ.

---

## 13. Multi-tenancy (nhiều khách hàng trên một hệ)

| Cách | Mô tả |
|------|-------|
| Cột `tenant_id` | Mọi bảng nghiệp vụ có `tenant_id`; index đầu `(tenant_id, …)` |
| Schema per tenant | Tách schema SQL |
| Database per tenant | Tách DB |

Phổ biến SaaS nhỏ/vừa: **`tenant_id` trên hàng** + kỷ luật không quên filter.

---

## Checklist tự kiểm

- [ ] Soft delete ảnh hưởng UNIQUE thế nào
- [ ] Vì sao tiền dùng DECIMAL / integer cents
- [ ] Snapshot khác gì denormalize “lười”
- [ ] Outbox giải quyết mất message ra sao
- [ ] Khi nào tránh EAV

## Bước tiếp

→ [09 — System Design × Database](../09-system-design-db/theory.md)
