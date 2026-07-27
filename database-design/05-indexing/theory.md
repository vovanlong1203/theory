# 05 — Indexing (Chỉ mục)

Index giúp DB **tìm hàng nhanh** mà không quét cả bảng (full table scan). Index cũng có giá: tốn ổ đĩa + làm chậm INSERT/UPDATE/DELETE.

Thiết kế schema tốt vẫn chậm nếu **không index đúng access pattern**.

---

## 1. Ẩn dụ đơn giản

Sách không có mục lục → phải lật từng trang tìm “Normalization”.  
Index = mục lục: từ khóa → số trang (→ vị trí hàng trên đĩa).

Primary key thường đã có index sẵn.

---

## 2. B-Tree Index — loại mặc định

Hầu hết DBMS dùng **B-Tree** (hoặc biến thể) cho index thông thường.

Phù hợp:

- So sánh `=`, `<`, `>`, `BETWEEN`
- `ORDER BY` cột đã index
- Prefix của chuỗi (`LIKE 'ao%'`) — tùy engine/collation

Không phù hợp tốt:

- `LIKE '%ao%'` (không neo đầu)
- Hàm bọc cột: `WHERE LOWER(email) = …` (trừ functional index)

---

## 3. Selectivity — độ chọn lọc

Index hiệu quả khi cột **phân biệt tốt** (nhiều giá trị khác nhau).

| Cột | Phân biệt | Index? |
|-----|-----------|--------|
| `email` | Rất cao | Nên (thường UNIQUE) |
| `order_id` trong items | Cao | Thường nên |
| `status` (4 giá trị) | Thấp | Đôi khi kết hợp composite; ít khi đơn lẻ |
| `is_deleted` (true/false) | Rất thấp | Hiếm khi đơn lẻ |

Low-selectivity vẫn hữu ích nếu kết hợp cột khác hoặc partial index (`WHERE is_deleted = false`).

---

## 4. Composite Index (nhiều cột)

Thứ tự cột **quan trọng**.

```sql
CREATE INDEX idx_orders_user_created
  ON orders (user_id, created_at);
```

Hữu ích cho:

```sql
WHERE user_id = 42
WHERE user_id = 42 AND created_at > '2026-01-01'
ORDER BY user_id, created_at
```

Ít hữu ích / không dùng được phần đầu nếu chỉ:

```sql
WHERE created_at > '2026-01-01'  -- thiếu user_id ở đầu index
```

**Quy tắc leftmost prefix:** index `(a, b, c)` hỗ trợ `(a)`, `(a,b)`, `(a,b,c)` — không hỗ trợ tốt `(b)` hoặc `(c)` đơn lẻ.

---

## 5. Covering Index (ý tưởng)

Nếu index đã chứa **mọi cột** query cần, DB có thể trả lời chỉ từ index (index-only scan) — nhanh hơn vì khỏi đọc bảng chính.

```sql
-- Query chỉ cần user_id, status, created_at
CREATE INDEX idx_orders_user_status_created
  ON orders (user_id, status, created_at);
```

Đừng cover mọi thứ — index phình to, ghi chậm.

---

## 6. Unique Index vs Index thường

- `UNIQUE` / PK → vừa ràng buộc vừa index  
- Index thường → chỉ tăng tốc tìm kiếm

```sql
CREATE UNIQUE INDEX ux_users_email ON users (email);
CREATE INDEX idx_orders_status ON orders (status);
```

---

## 7. Partial / Filtered Index (PostgreSQL mindset)

Chỉ index một phần hàng.

```sql
CREATE INDEX idx_orders_open
  ON orders (created_at)
  WHERE status IN ('pending', 'paid');
```

Nhỏ hơn, đúng với query “đơn còn mở”.

---

## 8. Chi phí của Index

| Thao tác | Ảnh hưởng |
|----------|-----------|
| `SELECT` đúng pattern | Nhanh hơn nhiều |
| `INSERT` / `UPDATE` / `DELETE` | Phải cập nhật index → chậm hơn |
| Ổ đĩa / RAM | Index chiếm thêm không gian |
| Quá nhiều index | Planner rối, ghi rất chậm |

**Nguyên tắc:** index theo query thật, không index mọi cột “cho chắc”.

---

## 9. Thiết kế schema với access pattern

Trước khi tạo bảng, liệt kê câu hỏi hệ thống phải trả lời nhanh:

| Câu hỏi | Gợi ý index |
|---------|-------------|
| Đơn của user X, mới nhất trước | `(user_id, created_at DESC)` |
| Tìm product theo SKU | `UNIQUE(sku)` |
| Order items theo order | `(order_id)` — thường có sẵn nếu FK được index (tùy DB) |
| Lọc product theo category + price | `(category_id, price)` |

**Foreign key:** nhiều DBMS **không** tự index cột FK. Nên cân nhắc index FK nếu hay join/filter theo nó.

---

## 10. EXPLAIN mindset (chưa cần thuộc cú pháp)

Khi nghi ngờ chậm, nhìn plan:

- **Seq Scan** trên bảng lớn + filter hẹp → thiếu index?  
- **Index Scan / Index Only Scan** → đang dùng index  
- **Nested Loop / Hash Join / Merge Join** → cách join; có thể liên quan index phía join key  

Bạn chưa cần thành DBA; cần phản xạ: *query này đi theo cột nào → cột đó có index phù hợp không?*

---

## 11. Ví dụ MiniShop — bộ index hợp lý ban đầu

```sql
-- PK/UNIQUE đã có index: users.id, users.email, products.sku, …

CREATE INDEX idx_products_category ON products (category_id);
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);
CREATE INDEX idx_order_items_order ON order_items (order_id);
CREATE INDEX idx_order_items_product ON order_items (product_id);
```

Thêm dần khi có query chậm — không đoán mò hàng loạt.

---

## Checklist tự kiểm

- [ ] Giải thích trade-off đọc nhanh vs ghi chậm
- [ ] Áp dụng leftmost prefix cho index `(user_id, created_at)`
- [ ] Biết cột nào selectivity cao/thấp
- [ ] Nêu vì sao snapshot/query pattern quyết định index
- [ ] Nhớ FK có thể cần index thủ công

## Bước tiếp

→ [06 — Transactions](../06-transactions/theory.md)
