# 02 — Keys & Constraints

Keys và constraints bảo vệ **tính toàn vẹn dữ liệu** (data integrity): DB từ chối dữ liệu “sai luật” thay vì để app tự nhớ.

---

## 1. Candidate Key

Tập cột (hoặc 1 cột) đủ để **nhận diện duy nhất** một hàng, và tối thiểu (không thừa cột).

Ví dụ `users`:

| id | email | phone | name |
|----|-------|-------|------|
| 1 | a@mail.com | 0901… | An |
| 2 | b@mail.com | 0902… | Bình |

Candidate keys có thể là: `{id}`, `{email}`, `{phone}` (nếu business đảm bảo phone unique).

---

## 2. Primary Key (PK)

Một candidate key được chọn làm **định danh chính** của bảng.

Quy tắc:

- UNIQUE + NOT NULL
- Ổn định theo thời gian (không đổi lung tung)
- Thường dùng **surrogate key**: `id` số tự tăng / UUID

```sql
CREATE TABLE users (
  id    BIGSERIAL PRIMARY KEY,   -- surrogate
  email VARCHAR(255) NOT NULL UNIQUE,
  name  VARCHAR(100) NOT NULL
);
```

### Surrogate vs Natural key

| Loại | Ví dụ | Ưu | Nhược |
|------|-------|----|-------|
| **Natural** | email, mã CCCD | Có ý nghĩa nghiệp vụ | Có thể đổi; đôi khi nhạy cảm |
| **Surrogate** | `id`, UUID | Ổn định, ngắn khi join | Thêm cột “nhân tạo” |

Thực tế phổ biến: **PK = surrogate**, natural unique → `UNIQUE` constraint.

---

## 3. Foreign Key (FK)

Cột (hoặc tập cột) trỏ tới PK/UNIQUE của bảng khác → đảm bảo **referential integrity**.

```sql
CREATE TABLE orders (
  id         BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id),
  status     VARCHAR(20) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Không thể tạo order với `user_id = 999` nếu user 999 không tồn tại.

### Hành vi khi xóa/sửa cha

| Option | Ý nghĩa |
|--------|---------|
| `RESTRICT` / `NO ACTION` | Chặn xóa user nếu còn order |
| `CASCADE` | Xóa user → xóa luôn order |
| `SET NULL` | Xóa user → `user_id` của order = NULL |
| `SET DEFAULT` | Đặt về giá trị mặc định |

Ví dụ MiniShop: thường **không CASCADE xóa user** nếu còn lịch sử đơn — dùng soft delete hoặc chặn xóa.

---

## 4. Alternate Key / UNIQUE

Candidate key không được chọn làm PK → thường gắn `UNIQUE`.

```sql
email VARCHAR(255) NOT NULL UNIQUE
```

Hoặc unique tổ hợp:

```sql
UNIQUE (order_id, product_id)  -- mỗi sản phẩm chỉ 1 dòng trong 1 đơn
```

---

## 5. Composite Key

PK gồm nhiều cột.

```sql
CREATE TABLE order_items (
  order_id   BIGINT NOT NULL REFERENCES orders(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  quantity   INT NOT NULL,
  unit_price DECIMAL(12, 2) NOT NULL,
  PRIMARY KEY (order_id, product_id)
);
```

Một cặp `(order_id, product_id)` là duy nhất. Nhiều team vẫn thêm `id` riêng cho dễ ORM — cả hai đều hợp lệ nếu hiểu trade-off.

---

## 6. Constraints khác

### NOT NULL

Cột bắt buộc có giá trị. Dùng khi nghiệp vụ không cho “thiếu”.

### CHECK

Ràng buộc biểu thức trên hàng.

```sql
price DECIMAL(12, 2) NOT NULL CHECK (price >= 0),
stock INT NOT NULL CHECK (stock >= 0),
status VARCHAR(20) NOT NULL CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled'))
```

### DEFAULT

Giá trị mặc định khi INSERT không truyền cột đó.

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT now()
```

---

## 7. Integrity — 3 tầng cần nhớ

| Loại | Ý nghĩa | Công cụ |
|------|---------|---------|
| **Entity integrity** | Mỗi hàng nhận diện được | PK |
| **Referential integrity** | Quan hệ không “mồ côi” | FK |
| **Domain integrity** | Giá trị đúng miền | kiểu dữ liệu, CHECK, NOT NULL |

App vẫn validate UX; DB là **lớp bảo vệ cuối**.

---

## 8. Ví dụ tổng hợp MiniShop

```sql
CREATE TABLE categories (
  id   BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE products (
  id          BIGSERIAL PRIMARY KEY,
  category_id BIGINT REFERENCES categories(id),
  sku         VARCHAR(50) NOT NULL UNIQUE,
  name        VARCHAR(200) NOT NULL,
  price       DECIMAL(12, 2) NOT NULL CHECK (price >= 0),
  stock       INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE users (
  id    BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  name  VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
  id         BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id),
  status     VARCHAR(20) NOT NULL
             CHECK (status IN ('pending','paid','shipped','cancelled')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
  id         BIGSERIAL PRIMARY KEY,
  order_id   BIGINT NOT NULL REFERENCES orders(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  quantity   INT NOT NULL CHECK (quantity > 0),
  unit_price DECIMAL(12, 2) NOT NULL CHECK (unit_price >= 0),
  UNIQUE (order_id, product_id)
);
```

Đọc schema này và tự hỏi: *constraint nào ngăn lỗi gì?*

---

## Checklist tự kiểm

- [ ] Phân biệt Candidate / Primary / Alternate / Foreign key
- [ ] Biết khi nào dùng surrogate vs natural key
- [ ] Giải thích được CASCADE vs RESTRICT
- [ ] Viết được UNIQUE tổ hợp cho `order_items`
- [ ] Nêu 3 loại integrity

## Bước tiếp

→ [03 — Relationships](../03-relationships/theory.md)
