# 01 — Nền tảng Database

## 1. Database là gì?

**Database (CSDL)** là nơi lưu trữ dữ liệu có tổ chức, để nhiều ứng dụng/người dùng đọc–ghi một cách nhất quán, an toàn và có thể truy vấn.

**DBMS** (Database Management System) là phần mềm quản lý database: PostgreSQL, MySQL, SQL Server, MongoDB…

```
Ứng dụng  →  DBMS  →  Data files (ổ đĩa)
              ↑
         Query language (SQL / API)
```

---

## 2. Data Model — cách “nhìn” dữ liệu

| Model | Ý tưởng | Ví dụ hệ thống |
|-------|---------|----------------|
| **Relational** | Bảng + quan hệ (FK) | PostgreSQL, MySQL |
| **Document** | JSON/BSON documents | MongoDB, CouchDB |
| **Key-Value** | key → value | Redis, DynamoDB |
| **Wide-column** | hàng rộng, cột linh hoạt | Cassandra, Bigtable |
| **Graph** | nodes + edges | Neo4j |

Phần lớn hệ thống nghiệp vụ bắt đầu với **Relational**. Các model khác dùng khi access pattern đòi hỏi.

---

## 3. Khối xây dựng của Relational Model

### Table (bảng / relation)

Tập các hàng cùng cấu trúc.

### Row / Record (hàng / tuple)

Một thực thể cụ thể: một user, một order.

### Column / Field / Attribute (cột)

Một thuộc tính: `email`, `price`, `created_at`.

### Domain / Data type

Kiểu giá trị hợp lệ của cột: `INTEGER`, `VARCHAR(255)`, `DECIMAL(12,2)`, `TIMESTAMPTZ`, `BOOLEAN`.

### Schema

Định nghĩa cấu trúc: tên bảng, cột, kiểu, ràng buộc. Schema = “hợp đồng” giữa app và DB.

---

## 4. Ví dụ MiniShop — bảng `products`

| id | name | price | stock | category_id |
|----|------|-------|-------|-------------|
| 1 | Áo thun trắng | 199000 | 50 | 10 |
| 2 | Giày chạy | 890000 | 12 | 20 |

Trong SQL:

```sql
CREATE TABLE products (
  id           BIGINT PRIMARY KEY,
  name         VARCHAR(200) NOT NULL,
  price        DECIMAL(12, 2) NOT NULL,
  stock        INT NOT NULL DEFAULT 0,
  category_id  BIGINT
);
```

Mỗi hàng = 1 sản phẩm. Mỗi cột = 1 thuộc tính. `id` định danh duy nhất hàng.

---

## 5. Instance vs Schema

- **Schema**: cấu trúc (có cột `price` kiểu DECIMAL).
- **Instance**: dữ liệu tại một thời điểm (hiện có 2 sản phẩm như bảng trên).

Schema ít đổi; instance đổi liên tục khi app chạy.

---

## 6. SQL — ngôn ngữ làm việc với relational DB

| Nhóm | Việc làm | Ví dụ |
|------|----------|-------|
| **DDL** | Định nghĩa cấu trúc | `CREATE TABLE`, `ALTER`, `DROP` |
| **DML** | Thao tác dữ liệu | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **DCL** | Phân quyền | `GRANT`, `REVOKE` |
| **TCL** | Giao dịch | `BEGIN`, `COMMIT`, `ROLLBACK` |

Bạn chưa cần nhớ hết cú pháp. Quan trọng: **DDL = thiết kế**, **DML = dùng**.

---

## 7. Tại sao cần “thiết kế” database?

Thiết kế kém dẫn đến:

- Trùng dữ liệu → sửa một chỗ quên chỗ khác
- Khó truy vấn / chậm
- Mất tính toàn vẹn (order trỏ tới product không tồn tại)
- Khó mở rộng khi thêm tính năng

Thiết kế tốt = **đúng nghiệp vụ + truy vấn hiệu quả + dễ bảo trì**.

---

## 8. Ba câu hỏi khi nhìn mọi bảng

1. **Thực thể này là gì?** (User? Order? Event log?)
2. **Một hàng đại diện cho gì?** (1 user? 1 lần mua? 1 phiên bản?)
3. **App sẽ đọc/ghi thế nào?** (theo id? theo ngày? theo user?)

Access pattern quyết định schema nhiều không kém nghiệp vụ.

---

## Checklist tự kiểm

- [ ] Phân biệt được Database vs DBMS
- [ ] Nêu được Table / Row / Column / Schema
- [ ] Biết Relational khác Document/KV ở điểm nào
- [ ] Nhìn bảng `products` và giải thích mỗi cột có ý nghĩa gì
- [ ] Phân biệt DDL và DML

## Bước tiếp

→ [02 — Keys & Constraints](../02-keys-constraints/theory.md)
