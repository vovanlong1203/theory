# 04 — Normalization & Denormalization

Normalization = tổ chức bảng để **giảm trùng lặp** và **tránh anomaly** khi insert/update/delete.

Không phải lúc nào cũng “normalize tối đa”. Mục tiêu: **đúng nghiệp vụ + dễ bảo trì**, rồi tối ưu theo access pattern.

---

## 1. Anomaly — vì sao cần normalize

Giả sử nhồi hết vào một bảng “xấu”:

| order_id | user_name | user_email | product_name | price | qty |
|----------|-----------|------------|--------------|-------|-----|
| 1 | An | a@mail.com | Áo | 100 | 2 |
| 1 | An | a@mail.com | Giày | 500 | 1 |
| 2 | An | a@mail.com | Áo | 100 | 1 |

Vấn đề:

| Anomaly | Ví dụ |
|---------|-------|
| **Update** | An đổi email → phải sửa nhiều hàng; sót 1 hàng = lệch |
| **Insert** | Muốn thêm user chưa từng order → không có chỗ “tự nhiên” |
| **Delete** | Xóa order cuối của An → mất luôn thông tin An |

Normalization tách thực thể để mỗi fact lưu **một nơi**.

---

## 2. Functional Dependency (phụ thuộc hàm)

Ký hiệu: `A → B` nghĩa là biết A thì suy ra được B.

Ví dụ:

- `user_id → email, name`
- `product_id → name, price` (giá catalog hiện tại)
- `(order_id, product_id) → quantity, unit_price`

Hiểu dependency là chìa khóa để hiểu các dạng chuẩn.

---

## 3. 1NF — First Normal Form

**Quy tắc:** Mỗi ô chứa giá trị nguyên tử (atomic); không list/array trong một cột; mỗi hàng có định danh.

### Vi phạm

| id | name | phones |
|----|------|--------|
| 1 | An | 0901, 0902 |

### Đạt 1NF

**Cách A — bảng con:**

```
users(id, name)
user_phones(user_id, phone)
```

**Cách B — nhiều hàng / cấu trúc đúng kiểu** (tùy DB; vẫn cần nghĩ atomic theo nghiệp vụ).

---

## 4. 2NF — Second Normal Form

**Quy tắc:** Đã 1NF + mọi cột không khóa phụ thuộc **toàn bộ** khóa chính (không phụ thuộc một phần).

Chỉ “đau” khi PK **composite**.

### Vi phạm

`order_items` với PK `(order_id, product_id)`:

| order_id | product_id | quantity | product_name | order_date |
|----------|------------|----------|--------------|------------|
| 1 | 10 | 2 | Áo | 2026-01-01 |

- `quantity` phụ thuộc cả `(order_id, product_id)` → OK  
- `product_name` chỉ phụ thuộc `product_id` → **partial dependency**  
- `order_date` chỉ phụ thuộc `order_id` → **partial dependency**

### Đạt 2NF

Tách:

- `orders(order_id, order_date, …)`
- `products(product_id, product_name, …)`
- `order_items(order_id, product_id, quantity, …)`

---

## 5. 3NF — Third Normal Form

**Quy tắc:** Đã 2NF + không có phụ thuộc bắc cầu:  
cột không khóa không được phụ thuộc vào cột không khóa khác.

### Vi phạm

| product_id | name | category_id | category_name |
|------------|------|-------------|----------------|
| 1 | Áo | 10 | Thời phục |

`product_id → category_id → category_name`  
⇒ `category_name` phụ thuộc bắc cầu qua `category_id`.

### Đạt 3NF

```
products(product_id, name, category_id)
categories(category_id, category_name)
```

---

## 6. BCNF (Boyce–Codd) — nắm ý

Siết hơn 3NF: mọi determinant của dependency phải là candidate key.

Ít gặp trong schema đời thường; khi có nhiều overlapping candidate keys mới đau đầu. Thực tế design app: **nhắm 3NF là đủ tốt** cho hầu hết nghiệp vụ.

---

## 7. MiniShop sau khi normalize (mục tiêu 3NF)

```
users        (id, email, name)
categories   (id, name)
products     (id, category_id, name, price, stock)
orders       (id, user_id, status, created_at)
order_items  (id, order_id, product_id, quantity, unit_price)
```

Mỗi fact một chỗ:

- Email user chỉ trong `users`
- Tên category chỉ trong `categories`
- Giá catalog hiện tại trong `products`
- Giá lúc mua trong `order_items.unit_price` (snapshot)

---

## 8. Denormalization — phá chuẩn có chủ đích

Normalize tối đa có thể làm **đọc chậm / join nhiều**. Denormalize = chấp nhận trùng để đọc nhanh hoặc giữ lịch sử.

### Case 1 — Snapshot lịch sử

`order_items.unit_price` copy từ `products.price` lúc đặt hàng.  
Giá catalog đổi sau **không** được sửa đơn cũ.

### Case 2 — Counter / aggregate cache

```
posts(id, title, like_count)  -- like_count cập nhật khi có like
```

Trùng với bảng `likes`, nhưng tránh `COUNT(*)` mỗi lần xem.

### Case 3 — Read model

Bảng `user_order_summary(user_id, total_spent, last_order_at)` phục vụ dashboard.

### Nguyên tắc

1. Normalize trước cho đúng.  
2. Đo / biết rõ query chậm.  
3. Denormalize **có lý do + kế hoạch cập nhật** (trigger, app code, job).  
4. Ghi rõ “source of truth” là bảng nào.

---

## 9. “Chuẩn” trong thực tế

| Mức | Khi dùng |
|-----|----------|
| 3NF | OLTP nghiệp vụ (order, user, inventory) |
| Có denormalize chọn lọc | Báo cáo, feed, counter, snapshot |
| Schema rộng / document | Access pattern đọc cả “cụm” một lần (NoSQL) |

---

## Checklist tự kiểm

- [ ] Giải thích update / insert / delete anomaly bằng ví dụ
- [ ] Phát hiện vi phạm 1NF, 2NF, 3NF trên bảng mẫu
- [ ] Normalize được bảng “xấu” ở đầu chương thành MiniShop
- [ ] Nêu 1 lý do denormalize hợp lệ (snapshot / counter)
- [ ] Phân biệt giá catalog vs `unit_price` trên đơn

## Bước tiếp

→ [05 — Indexing](../05-indexing/theory.md)
