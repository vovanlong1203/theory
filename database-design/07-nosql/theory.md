# 07 — NoSQL Data Models

NoSQL không phải “không SQL mãi mãi” — thường nghĩa là **mô hình không chỉ bảng quan hệ**, tối ưu theo access pattern và scale ngang.

Học NoSQL để **biết khi nào không dùng bảng quan hệ**, không phải để thay thế Postgres mọi nơi.

---

## 1. Vì sao NoSQL xuất hiện?

Relational mạnh về:

- Quan hệ phức tạp, join, constraint, transaction

Khó / đắt khi:

- Scale write cực lớn trên một máy
- Schema đổi liên tục, document lồng nhau tự nhiên
- Access pattern đơn giản kiểu key → value siêu nhanh
- Mô hình quan hệ dạng đồ thị (bạn bè, recommendation path)

---

## 2. Bốn họ chính

### A. Document Store

**Ý tưởng:** Lưu document JSON/BSON; một aggregate thường đọc một lần.

Ví dụ MongoDB — đơn hàng:

```json
{
  "_id": "o_1",
  "user_id": "u_42",
  "status": "paid",
  "items": [
    { "product_id": "p_10", "name": "Áo", "qty": 2, "unit_price": 100000 },
    { "product_id": "p_20", "name": "Giày", "qty": 1, "unit_price": 500000 }
  ],
  "created_at": "2026-07-25T01:00:00Z"
}
```

| Ưu | Nhược |
|----|-------|
| Khớp object trong app | Join yếu / đắt |
| Schema linh hoạt | Dễ trùng dữ liệu nếu embed sai |
| Đọc cả aggregate nhanh | Constraint referential ít hơn SQL |

**Embed vs Reference:**

- Embed `items` trong order → tốt vì luôn lấy cùng order  
- Chỉ reference `user_id` → user đổi tên không phải sửa mọi order (hoặc cố ý snapshot name)

### B. Key-Value

**Ý tưởng:** `GET key` / `SET key value` cực đơn giản, cực nhanh.

Ví dụ Redis:

```
session:abc123  →  { user_id: 42, expires: … }
cart:42         →  [{product_id:10, qty:2}, …]
product:10:stock → 50
```

Dùng tốt: cache, session, rate limit, leaderboard (cấu trúc đặc thù Redis).

Không dùng tốt làm hệ thống quan hệ phức tạp một mình.

### C. Wide-Column

**Ý tưởng:** Hàng có thể có rất nhiều cột; thiết kế theo **query trước** (Cassandra, Scylla, Bigtable).

Partition key quyết định node chứa data. Sai partition key → hotspot / không query được.

Ví dụ mindset Cassandra:

```
PRIMARY KEY ((user_id), created_at, order_id)
-- Query chính: lấy orders của 1 user theo thời gian
```

Nếu bạn cần “tìm order theo product” → thường cần bảng khác (denormalize theo query).

### D. Graph

**Ý tưởng:** Node + relationship là công dân hạng nhất.

```
(An)-[:FRIEND]->(Bình)-[:FRIEND]->(Chi)
```

Mạnh khi câu hỏi dạng đường đi / lân cận nhiều hop: social, fraud ring, knowledge graph.

---

## 3. So sánh nhanh với Relational

| Nhu cầu | Ưu tiên gần đúng |
|---------|------------------|
| Nghiệp vụ kế toán, đơn hàng, inventory chặt | Relational (Postgres…) |
| Session / cache / realtime counter | Key-Value (Redis) |
| Catalog linh hoạt, content, event log dạng document | Document |
| Time-series write cực lớn, query theo partition rõ | Wide-column / chuyên biệt |
| Quan hệ mạng phức tạp | Graph |

Hệ thống thật thường **polyglot**: Postgres + Redis + search engine…

---

## 4. CAP / trade-off (mức lý thuyết cần có)

Trong hệ phân tán, khi network partition xảy ra, phải chọn ưu tiên:

- **C**onsistency — mọi node thấy cùng dữ liệu  
- **A**vailability — luôn đáp ứng  
- **P**artition tolerance — chịu mất mạng giữa node (thực tế bắt buộc)

Nhiều NoSQL hướng **AP + eventual consistency**: tạm thời lệch, sau cùng hội tụ.

Relational single-node: gần như không phải chọn CAP kiểu cluster; khi làm replica/failover thì trade-off xuất hiện.

Bạn chỉ cần nhớ: **multi-node = phải hiểu độ trễ đồng bộ và stale read**.

---

## 5. “Schema design” phía Document — ví dụ MiniShop

### Cách Relational (đã học)

Nhiều bảng + join.

### Cách Document (order-centric)

Lưu order kèm items (embed). Product catalog vẫn có collection riêng.

Câu hỏi quyết định embed:

1. Có luôn đọc cùng nhau không?  
2. Tập con có bị phình vô hạn không? (embed list 1 triệu phần tử = xấu)  
3. Có bị cập nhật độc lập với tần suất cao không?

**Quy tắc ngón tay:** embed dữ liệu thuộc vòng đời aggregate; reference thực thể độc lập dùng chung.

---

## 6. Khi nào *không* nhảy sang NoSQL

- Team nhỏ, nghiệp vụ form/CRUD chuẩn  
- Cần join + constraint + transaction mạnh  
- Chưa có vấn đề scale thật sự  

“Dùng Mongo cho chắc” khi không có lý do access pattern = nợ kỹ thuật.

---

## Checklist tự kiểm

- [ ] Nêu 4 họ NoSQL + mỗi họ 1 use case
- [ ] Phân biệt embed vs reference trong document
- [ ] Biết Redis thường đứng vai trò gì cạnh Postgres
- [ ] Hiểu wide-column thiết kế theo query trước
- [ ] Nêu 1 lý do giữ relational cho MiniShop core

## Bước tiếp

→ [08 — Schema Patterns](../08-schema-patterns/theory.md)
