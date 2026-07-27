# 06 — Transactions & Isolation

Transaction (giao dịch) nhóm nhiều thao tác thành **một đơn vị công việc**: hoặc tất cả thành công, hoặc như chưa từng xảy ra.

Thiết kế DB không chỉ là bảng — còn là **đảm bảo đúng khi nhiều người cùng ghi**.

---

## 1. Ví dụ cổ điển — trừ kho

Đặt hàng 1 sản phẩm:

1. Đọc `stock`  
2. Nếu `stock >= qty` thì trừ kho  
3. Tạo `orders` + `order_items`

Nếu hai user cùng lúc mua món cuối cùng mà không có transaction/locking đúng → **over-sell**.

---

## 2. ACID

| Chữ | Ý nghĩa | Ví dụ |
|-----|---------|-------|
| **A**tomicity | Tất cả hoặc không gì cả | Trừ kho fail → không tạo order |
| **C**onsistency | Từ trạng thái hợp lệ → hợp lệ | Không âm stock nếu có CHECK + logic đúng |
| **I**solation | Giao dịch đồng thời không “làm bẩn” nhau tùy mức | User A không thấy nửa chừng của B |
| **D**urability | Đã COMMIT thì còn sau crash | Ghi vào WAL / đĩa |

“Consistency” ở ACID khác với “eventual consistency” bên distributed systems — đừng gộp một nghĩa.

---

## 3. Vòng đời

```sql
BEGIN;
  -- các câu lệnh
COMMIT;    -- xác nhận
-- hoặc
ROLLBACK;  -- hủy toàn bộ
```

Lỗi giữa chừng / disconnect thường dẫn tới rollback (tùy client/DB).

---

## 4. Anomalies khi thiếu isolation

### Dirty Read

Đọc dữ liệu **chưa commit** của transaction khác. Transaction kia rollback → bạn đã đọc “ma”.

### Non-Repeatable Read

Đọc cùng hàng hai lần trong một transaction → giá trị **đổi** vì transaction khác đã commit update.

### Phantom Read

Đọc một tập hàng theo điều kiện (`WHERE status = 'pending'`) hai lần → **thêm/bớt hàng** vì transaction khác insert/delete.

### Lost Update

Hai transaction đọc cùng giá trị, cùng ghi đè → mất một bản cập nhật.

```
T1 đọc stock=1
T2 đọc stock=1
T1 ghi stock=0
T2 ghi stock=0  -- lẽ ra phải fail hoặc còn xét lại
```

---

## 5. Isolation Levels

Từ “lỏng” → “chặt” (tên chuẩn SQL; chi tiết từng DB hơi khác):

| Level | Dirty | Non-repeatable | Phantom | Ghi chú |
|-------|-------|----------------|---------|---------|
| Read Uncommitted | có thể | có | có | Hiếm dùng |
| Read Committed | không | có | có | Default nhiều DB (PostgreSQL, Oracle…) |
| Repeatable Read | không | không | tùy DB | MySQL InnoDB gần như chống phantom bằng gap lock |
| Serializable | không | không | không | Chặt nhất, dễ conflict/retry |

**Càng chặt → càng an toàn, càng dễ chờ khóa / restart transaction.**

---

## 6. PostgreSQL — góc nhìn thực dụng

Default: **Read Committed**.

- Dùng **MVCC**: đọc không block ghi theo kiểu lock hàng truyền thống như nhiều người tưởng.
- `SERIALIZABLE` có thể báo lỗi serialization failure → app **retry**.
- Với trừ kho, pattern phổ biến:

```sql
BEGIN;
SELECT stock FROM products WHERE id = 10 FOR UPDATE;  -- khóa hàng
-- kiểm tra & trừ
UPDATE products SET stock = stock - 1 WHERE id = 10;
INSERT INTO orders …;
COMMIT;
```

Hoặc một câu điều kiện:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 10 AND stock >= 1;
-- nếu rowcount = 0 → hết hàng
```

---

## 7. Lock — ý tưởng cần có

| Loại | Ý |
|------|---|
| **Row lock** | Khóa từng hàng đang sửa |
| **FOR UPDATE** | Khóa hàng đọc để cập nhật an toàn |
| **Optimistic locking** | Cột `version`; update `WHERE version = ?` |
| **Pessimistic locking** | Khóa trước khi sửa (FOR UPDATE) |

Optimistic hợp khi conflict hiếm. Pessimistic hợp khi conflict dày (kho, ghế ngồi, số dư).

---

## 8. Transaction và thiết kế schema

Schema hỗ trợ transaction tốt khi:

- Ràng buộc (PK/FK/CHECK/UNIQUE) phản ánh luật nghiệp vụ  
- Không phụ thuộc “đọc rồi ghi” không khóa trên dữ liệu đua tranh  
- Có chỗ lưu **idempotency key** cho thanh toán / webhook  

Ví dụ idempotency:

```sql
CREATE TABLE payment_intents (
  idempotency_key VARCHAR(100) PRIMARY KEY,
  order_id BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL
);
```

Gọi lại cùng key → không trừ tiền hai lần.

---

## 9. Phân hệ thống: một DB vs nhiều service

- **Một DB + transaction cục bộ**: ACID trong tầm tay.  
- **Nhiều service / nhiều DB**: không còn một transaction ACID xuyên suốt dễ dàng → cần saga, outbox, eventual consistency (chương 08–09).

Đừng “microservices hóa” trước khi hiểu transaction một DB.

---

## Checklist tự kiểm

- [ ] Giải thích ACID bằng ví dụ đặt hàng
- [ ] Phân biệt dirty / non-repeatable / phantom / lost update
- [ ] Biết Read Committed vs Serializable trade-off
- [ ] Mô tả được `SELECT … FOR UPDATE` dùng khi nào
- [ ] Hiểu vì sao idempotency key cần UNIQUE

## Bước tiếp

→ [07 — NoSQL](../07-nosql/theory.md)
