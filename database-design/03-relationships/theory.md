# 03 — Relationships (Quan hệ giữa thực thể)

Quan hệ mô tả **cách các thực thể liên kết**. Thiết kế sai quan hệ → trùng dữ liệu hoặc không thể trả lời câu hỏi nghiệp vụ.

---

## 1. Cardinality

| Loại | Ý nghĩa | Ví dụ |
|------|---------|-------|
| **1:1** | Một A gắn đúng một B | User ↔ UserProfile |
| **1:N** | Một A gắn nhiều B | User → nhiều Orders |
| **N:N** | Nhiều A gắn nhiều B | Products ↔ Tags |

Còn **optional / mandatory**: “phải có” hay “có thể không có”.

Ví dụ: Order **phải** thuộc 1 User (mandatory). Product **có thể** chưa có Category (optional).

---

## 2. One-to-Many (1:N) — phổ biến nhất

FK nằm ở phía **N** (phía “nhiều”).

```
users (1) ──────< orders (N)
         user_id
```

```sql
-- FK ở orders
orders.user_id → users.id
```

Một user có nhiều order; mỗi order thuộc đúng một user.

### Ví dụ đọc

```sql
SELECT o.id, o.status
FROM orders o
WHERE o.user_id = 42;
```

---

## 3. One-to-One (1:1)

Hai cách thường gặp:

### A. FK + UNIQUE ở một phía

```sql
CREATE TABLE user_profiles (
  user_id    BIGINT PRIMARY KEY REFERENCES users(id),
  bio        TEXT,
  avatar_url TEXT
);
```

`user_id` vừa PK vừa FK → tối đa một profile / user.

### B. Tách bảng vì lý do kỹ thuật

- Cột ít dùng / nặng (BLOB, JSON lớn)
- Bảo mật (PII tách riêng)
- Mở rộng dần module

Đừng tách 1:1 chỉ vì “nhìn gọn” — mỗi join thêm chi phí.

---

## 4. Many-to-Many (N:N)

Không gắn FK trực tiếp hai chiều. Dùng **bảng trung gian** (junction / join / bridge table).

```
products >──────< tags
           product_tags
```

```sql
CREATE TABLE tags (
  id   BIGSERIAL PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE product_tags (
  product_id BIGINT NOT NULL REFERENCES products(id),
  tag_id     BIGINT NOT NULL REFERENCES tags(id),
  PRIMARY KEY (product_id, tag_id)
);
```

Mỗi hàng trong `product_tags` = “sản phẩm X mang tag Y”.

### Khi junction có thêm dữ liệu

```sql
CREATE TABLE enrollments (
  student_id  BIGINT NOT NULL REFERENCES students(id),
  course_id   BIGINT NOT NULL REFERENCES courses(id),
  enrolled_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  grade       CHAR(2),
  PRIMARY KEY (student_id, course_id)
);
```

Đây vẫn là N:N, nhưng quan hệ **mang thuộc tính** (`enrolled_at`, `grade`).

---

## 5. Self-referencing (quan hệ tự thân)

Bảng trỏ tới chính nó.

```sql
CREATE TABLE categories (
  id        BIGSERIAL PRIMARY KEY,
  parent_id BIGINT REFERENCES categories(id),
  name      VARCHAR(100) NOT NULL
);
```

```
Điện tử
 ├── Điện thoại
 └── Laptop
      └── Gaming
```

Dùng cho cây danh mục, org chart, comment reply…

Trade-off: truy vấn cây sâu có thể cần recursive CTE hoặc mô hình khác (path enumeration, nested set, closure table) — học sau khi nắm nền.

---

## 6. Identifying vs Non-identifying

- **Identifying**: PK của con chứa FK cha (con không tồn tại độc lập).  
  Ví dụ: `order_items` với PK `(order_id, product_id)`.
- **Non-identifying**: Con có PK riêng; FK chỉ là thuộc tính.  
  Ví dụ: `orders.id` riêng, `user_id` chỉ là FK.

ERD thường ký hiệu khác nhau; quan trọng là hiểu **vòng đời phụ thuộc**.

---

## 7. Polymorphism — cẩn thận

“Một comment gắn được vào Post **hoặc** Product”.

Cách hay gặp (không chuẩn FK chặt):

```sql
-- anti-pattern nhẹ nếu không có check
comments (
  id, body,
  target_type,  -- 'post' | 'product'
  target_id
)
```

Vấn đề: DB không đảm bảo `target_id` tồn tại đúng bảng.

Cách sạch hơn (tùy case):

- Bảng riêng `post_comments`, `product_comments`
- Hoặc bảng liên kết riêng từng loại

Chọn theo **tần suất truy vấn + mức cần integrity**.

---

## 8. Ví dụ tổng hợp MiniShop (ERD chữ)

```
categories (1) ──< products
users (1) ──< orders (1) ──< order_items >── products
products >──< tags   (qua product_tags)
```

Diễn giải:

1. Một category có nhiều product  
2. Một user có nhiều order  
3. Một order có nhiều order_item  
4. Mỗi order_item thuộc một product  
5. Product và Tag là N:N  

---

## 9. Lỗi thiết kế quan hệ thường gặp

| Lỗi | Hậu quả |
|-----|---------|
| Nhét nhiều giá trị vào 1 cột (`tag1,tag2,tag3`) | Không query/filter sạch |
| Copy tên user vào mọi order (không có FK) | Đổi tên user → lệch lịch sử / hoặc mất lịch sử tùy cách |
| N:N không có junction | Không biểu diễn được |
| 1:1 tách lung tung | Join thừa, schema phức tạp |

Lưu ý lịch sử đơn hàng: thường **snapshot** `unit_price`, `product_name` vào `order_items` vì giá có thể đổi sau — đây là denormalize có chủ đích (xem chương 04).

---

## Checklist tự kiểm

- [ ] Vẽ được 1:1, 1:N, N:N bằng ký hiệu đơn giản
- [ ] Biết FK đặt ở phía nào trong 1:N
- [ ] Tự viết được junction table cho Product–Tag
- [ ] Giải thích self-reference dùng khi nào
- [ ] Nêu được rủi ro polymorphic FK

## Bước tiếp

→ [04 — Normalization](../04-normalization/theory.md)
