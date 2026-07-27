# 12 — MySQL (InnoDB) sâu (cho người thiết kế schema)

MySQL production hiện đại = **InnoDB**. Đừng design trên MyISAM (không transaction FK đúng nghĩa).

---

## 1. Kiểu dữ liệu & “bẫy” thiết kế

| Kiểu | Khi dùng | Lưu ý |
|------|----------|-------|
| `BIGINT` + `AUTO_INCREMENT` / `BIGINT UNSIGNED` | PK | `SERIAL` không phải kiểu PG; dùng `AUTO_INCREMENT` hoặc trigger |
| `DECIMAL(p,s)` | Tiền | Bắt buộc cho money |
| `VARCHAR(n)` | Chuỗi có trần | InnoDB index prefix / giới hạn độ dài index — đừng `VARCHAR(5000)` làm unique tùy tiện |
| `TEXT` / `JSON` | Nội dung lớn / document | TEXT không cùng mọi index pattern như VARCHAR |
| `DATETIME` vs `TIMESTAMP` | Thời gian | `TIMESTAMP` có range hẹp + chuyển UTC theo session; nhiều team dùng `DATETIME(6)` + lưu UTC ở app |
| `ENUM` | Tập cố định | ALTER ENUM đau; cân nhắc lookup table hoặc VARCHAR + CHECK (8.0.16+) |
| `BOOLEAN` | Thực là `TINYINT(1)` | OK nhưng nhớ khi bind driver |
| `CHAR(36)` / `BINARY(16)` | UUID | BINARY(16) gọn hơn lưu UUID string |

### PK mẫu

```sql
id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY
```

Hoặc app-generated UUID / snowflake.

---

## 2. Charset & Collation — thiết kế “tiếng Nhật / Unicode”

Luôn set rõ từ đầu (schema/table):

```sql
DEFAULT CHARSET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci   -- MySQL 8 default hay gặp
```

| Vấn đề | Ảnh hưởng design |
|--------|------------------|
| `utf8` (3-byte) cũ | Không chứa hết emoji / một số ký tự |
| Collation `ci` (case-insensitive) | `UNIQUE(email)` coi `A@x` = `a@x` |
| So khớp tiếng Nhật | Cần hiểu collation / có thể dùng `utf8mb4_bin` khi cần phân biệt |

**Thiết kế cho client Nhật:** xác nhận charset `utf8mb4` ngay ngày đầu — sửa sau rất đau.

---

## 3. Constraint trong MySQL 8

### FK (InnoDB)

```sql
user_id BIGINT UNSIGNED NOT NULL,
CONSTRAINT fk_orders_user
  FOREIGN KEY (user_id) REFERENCES users(id),
...
```

- Engine **tạo index** cho cột FK nếu chưa có (khác Postgres).  
- Kiểu cột 2 phía phải tương thích (cùng signed/unsigned!).

### CHECK (từ 8.0.16 enforce thật)

```sql
CONSTRAINT chk_price CHECK (price >= 0)
```

Trước đó CHECK bị parse bỏ qua — đừng tin doc cũ.

### UNIQUE

```sql
UNIQUE KEY uk_users_email (email)
```

**Không có partial unique** như Postgres. Pattern thay thế:

```sql
-- Trick: unique kết hợp với sentinel
-- hoặc cột generated lưu email chỉ khi active

email_unique VARCHAR(255)
  GENERATED ALWAYS AS (
    IF(deleted_at IS NULL, email, NULL)
  ) STORED,
UNIQUE KEY uk_email_active (email_unique)
```

(NULL không đụng nhau trong UNIQUE MySQL — nhiều hàng `NULL` được phép.)

---

## 4. Index InnoDB — khác biệt sống còn

### Clustered primary key

**Toàn bộ dữ liệu hàng nằm trong B-Tree của PK.**

Hệ quả design:

| Chọn PK | Hệ quả |
|---------|--------|
| `BIGINT` tăng dần | Insert append cuối → thường tốt |
| UUID v4 random | Insert nhảy trang → fragmentation, chậm hơn |
| Secondary index | Lưu **PK value** làm con trỏ, không phải row pointer kiểu heap |

→ Secondary index “rộng” hơn tưởng nếu PK là UUID string dài.  
**Design tip InnoDB:** PK ngắn, ổn định, tăng dần khi có thể.

### Covering index

```sql
INDEX idx_user_created (user_id, created_at),
-- SELECT user_id, created_at, status có thể cần thêm status vào index
INDEX idx_user_created_status (user_id, created_at, status)
```

### Prefix index

```sql
INDEX idx_body (body(100))  -- chỉ 100 ký tự đầu
```

Tiết kiệm nhưng không thay UNIQUE đúng nghĩa trên full value.

### Fulltext

```sql
FULLTEXT INDEX ft_title_body (title, body)
-- MATCH(...) AGAINST(...)
```

Khác GIN/`tsvector` Postgres — đừng copy query.

### Functional index (MySQL 8.0.13+)

```sql
CREATE INDEX idx_email_lower ON users ((LOWER(email)));
```

---

## 5. Transaction & isolation InnoDB

Default: **REPEATABLE READ**.

InnoDB dùng **MVCC + next-key / gap locks** ở RR để giảm phantom.

| Khái niệm | Ý design |
|-----------|----------|
| Row lock | Update/delete hàng |
| Gap lock | Khóa khoảng trống index — ảnh hưởng insert cạnh range |
| Next-key | Record + gap |
| `SELECT … FOR UPDATE` | Khóa hàng đọc để sửa |

### Trừ kho an toàn

```sql
UPDATE products SET stock = stock - 1
WHERE id = ? AND stock >= 1;
```

Hoặc:

```sql
SELECT stock FROM products WHERE id = ? FOR UPDATE;
```

### Khác Postgres cần nhớ

- Ở RR, một số range lock **chặt hơn** → dễ deadlock hơn khi insert/update dày.  
- Design transaction **ngắn**, thứ tự lock nhất quán (`ORDER BY id`).  
- `SERIALIZABLE` ở MySQL ≈ RR + xử lý thêm; không giống hệt PG Serializable SSI.

---

## 6. JSON trong MySQL 8

```sql
metadata JSON NOT NULL,
-- generated column để index field nóng:
sku_code VARCHAR(64)
  GENERATED ALWAYS AS (json_unquote(json_extract(metadata, '$.sku'))) STORED,
INDEX idx_sku_code (sku_code)
```

Hoặc functional index trên expression JSON.

**Design:** field hay filter → promote ra cột thật / generated; đừng chỉ JSON extract mỗi request.

---

## 7. Generated columns

```sql
full_name VARCHAR(300)
  GENERATED ALWAYS AS (CONCAT(first_name, ' ', last_name)) STORED
```

`VIRTUAL` vs `STORED`: stored tốn đĩa, index dễ hơn.

Dùng cho: soft-delete unique trick, denormalize có kiểm soát, extract JSON.

---

## 8. Partitioning MySQL

```sql
PARTITION BY RANGE (TO_DAYS(created_at)) (...)
```

Hạn chế: unique/PK phải gồm cột partition.  
Ảnh hưởng thiết kế PK phức hợp — cân nhắc trước khi partition.

---

## 9. Online DDL & migration thực tế

MySQL có `ALGORITHM=INPLACE/INSTANT` tùy thao tác (phiên bản).

Nguyên tắc design/migrate:

1. Thêm cột mới nullable trước  
2. Backfill batch  
3. Đổi app đọc/ghi  
4. Drop cột cũ  

Tránh `ALTER` rewrite bảng lớn giờ cao điểm nếu chưa biết algorithm.

`pt-online-schema-change` / `gh-ost` — biết là công cụ tồn tại khi bảng trăm GB.

---

## 10. Replication mindset (ảnh hưởng design)

Classic: binlog + replica đọc.

| Hệ quả | Việc cần làm |
|--------|--------------|
| Replica lag | Đọc “vừa ghi” có thể stale → đọc primary khi cần read-your-writes |
| Schema change | Phải tương thích ngược tạm thời (expand/contract) |

---

## 11. Checklist thiết kế trên MySQL/InnoDB

1. Engine = InnoDB mọi bảng  
2. `utf8mb4` từ đầu  
3. PK ngắn tăng dần nếu insert nhiều  
4. Tiền = `DECIMAL` hoặc integer cents  
5. CHECK + FK + UNIQUE enforce luật  
6. Soft-delete unique → generated column pattern  
7. Index covering theo query thật  
8. Transaction ngắn; biết gap lock / deadlock  
9. JSON field nóng → generated + index  
10. Không giả định có EXCLUDE / partial unique như PG  

## Checklist tự kiểm

- [ ] Giải thích clustered PK InnoDB  
- [ ] Vì sao UUID v4 làm PK có thể hại insert  
- [ ] Soft-delete unique bằng generated column  
- [ ] Default isolation và hệ quả lock  
- [ ] Khác biệt FK index so với Postgres  

→ Tiếp: [13 — Chọn engine & portable design](../13-engine-design-choices/theory.md)
