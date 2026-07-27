# 09 — System Design × Database

Chương chốt: ghép lý thuyết DB vào **thiết kế hệ thống**. Khi phỏng vấn hoặc thiết kế sản phẩm, database thường là quyết định trung tâm.

---

## 1. Quy trình suy nghĩ (nên thuộc)

Khi nhận bài “Thiết kế hệ thống X”:

1. **Yêu cầu** — chức năng + phi chức năng (QPS, latency, size, consistency)  
2. **Entities** — thực thể & quan hệ chính  
3. **Access patterns** — đọc/ghi theo chiều nào, nóng nhất ở đâu  
4. **Chọn model DB** — relational / document / KV / … (có thể kết hợp)  
5. **Schema** — bảng/collection, key, index  
6. **Scale path** — cache, replica, partition khi nào  
7. **Consistency & failure** — mất message, double pay, hotspot  

Đừng nhảy ngay vào sharding.

---

## 2. Ước lượng thô (back-of-envelope)

Ví dụ MiniShop vừa:

- 10k users/ngày, 5% đặt hàng → 500 orders/ngày ≈ 0.006 order/s — **một Postgres dư sức**  
- 10M users, peak 5k order/s → cần queue, partition kho, không còn “một bảng đơn giản”

Công thức tư duy:

```
writes/s ≈ DAU × hành động_ghi_trung_bình / thời_gian_trong_ngày
(storage) ≈ records × bytes_per_record × retention × replication
```

Chỉ cần **đúng bậc độ lớn** (order of magnitude).

---

## 3. Đọc nhiều vs Ghi nhiều

| Đặc điểm | Hướng xử lý quanh DB |
|----------|----------------------|
| Read-heavy | Replica đọc, cache (Redis), CDN cho static, covering index |
| Write-heavy | Batch, queue, partition, tránh index thừa, append-only log |
| Read+Write cân | Schema chuẩn + cache chỗ nóng + theo dõi slow query |

---

## 4. Caching quanh Database

```
Client → App → Cache → DB
                 miss ↑
```

| Pattern | Ý |
|---------|---|
| **Cache-aside** | App đọc cache; miss thì đọc DB rồi ghi cache |
| **TTL** | Hết hạn tự động; chấp nhận stale ngắn |
| **Invalidate** | Khi ghi DB thì xóa/key cập nhật cache |

Vấn đề cổ điển: **cache stampede**, **stale data**. Với tiền/kho: đừng tin cache là source of truth.

Cache **key** thường theo access pattern: `user:42:orders:page1`, `product:10`.

---

## 5. Replication

```
Primary (write) ──replicate──> Replica 1 (read)
                            └> Replica 2 (read)
```

| Chế độ | Ý |
|--------|---|
| Asynchronous | Nhanh; có thể mất dữ liệu chưa kịp replicate nếu primary chết |
| Synchronous | An toàn hơn; latency cao hơn |

Đọc replica có thể **lag** → user vừa ghi xong đọc ngay có thể chưa thấy (read-your-writes). Giải pháp: đọc primary cho dữ liệu vừa ghi, hoặc session sticky.

---

## 6. Partitioning / Sharding

Chia dữ liệu thành mảnh.

### Partition (trong một DB)

Theo range thời gian, list, hash — quản lý bảng lớn, vacuum, archive.

```
orders_2026_01, orders_2026_02, …
-- hoặc PARTITION BY RANGE (created_at)
```

### Sharding (nhiều node)

Shard key ví dụ `user_id`:

```
shard = hash(user_id) % N
```

| Được | Mất |
|------|-----|
| Scale write | Cross-shard join/transaction khó |
| | Chọn sai key → hotspot |
| | Reshard đau |

**Chỉ shard khi đo được cần.** Nhiều hệ đi rất xa với vertical scale + replica + cache.

---

## 7. Chọn Primary Key ở quy mô lớn

| Loại | Ghi chú |
|------|---------|
| `BIGSERIAL` | Đơn giản; hotspot index cuối trên ghi cực lớn (tùy engine) |
| UUID v4 | Phân tán đẹp; index phân mảnh, lớn hơn |
| ULID / UUID v7 | Có thứ tự thời gian → thân thiện B-Tree hơn v4 |
| Snowflake ID | Phân tán, sortable |

Với MiniShop học tập: `BIGSERIAL` ổn. Biết UUID khi service tạo ID trước khi ghi DB.

---

## 8. Consistency choices trong thiết kế

| Nhu cầu | Hướng |
|---------|-------|
| Trừ tiền / trừ kho / đặt ghế | Strong consistency, transaction, lock |
| Đếm like, view, feed | Eventual OK; counter lệch nhẹ chấp nhận được |
| Tìm kiếm full-text | Index search (Elasticsearch) đồng bộ bất đồng bộ |
| Timeline social | Denormalize fan-out; chấp nhận độ trễ |

Câu hỏi vàng: **“User thấy sai trong 2 giây có sao không?”**

---

## 9. Case study ngắn — Checkout MiniShop

### Yêu cầu cốt lõi

- Tạo order từ giỏ  
- Không bán vượt stock  
- Thanh toán không trừ hai lần  
- User xem lịch sử order  

### Lựa chọn

- **DB chính:** PostgreSQL (quan hệ + ACID)  
- **Cache:** Redis cho session/cart; product page tùy chọn  
- **Schema:** `users`, `products`, `orders`, `order_items` (3NF + snapshot giá)  
- **Index:** `(user_id, created_at)` trên orders; FK indexes  
- **Concurrency:** `UPDATE stock WHERE stock >= qty` hoặc `FOR UPDATE`  
- **Thanh toán:** `idempotency_key` unique  
- **Side effect email/queue:** outbox  

### Khi nào nâng cấp

| Triệu chứng | Bước tiếp |
|-------------|-----------|
| Đọc lịch sử order chậm | Index + replica |
| Product page nóng | Cache |
| Báo cáo nặng đè OLTP | Read replica hoặc warehouse riêng |
| Write order vượt primary | Queue + batch; sau cùng mới shard theo user_id |

---

## 10. Checklist phỏng vấn / thiết kế

- [ ] Liệt kê entity + quan hệ trước khi chọn Mongo “cho linh hoạt”  
- [ ] Nói rõ access pattern #1 và #2  
- [ ] Biện minh SQL vs NoSQL bằng workload  
- [ ] Nêu bottleneck trước khi đề xuất shard  
- [ ] Nhắc transaction / idempotency cho luồng tiền & kho  
- [ ] Có phương án cache và rủi ro stale  
- [ ] Có kế hoạch migrate schema (expand → migrate → contract)  

---

## 11. Schema migration mindset

Đổi schema production an toàn:

1. **Expand** — thêm cột/bảng mới, app ghi cả hai nếu cần  
2. **Migrate** — backfill dữ liệu  
3. **Contract** — bỏ cột cũ khi không còn đọc  

Tránh một PR vừa drop cột vừa deploy app phụ thuộc cột đó.

---

## Bạn đã xong phần lý thuyết khi…

Có thể nhìn một đề (ví dụ “thiết kế Shopee thu nhỏ”) và:

1. Vẽ ERD mức logic  
2. Chỉ ra chỗ cần transaction  
3. Đề xuất index theo query  
4. Nói khi nào thêm Redis / replica  
5. Giải thích trade-off normalize vs snapshot  

---

## Checklist tự kiểm chương 09

- [ ] Thuộc quy trình 7 bước đầu chương  
- [ ] Phân biệt replica vs shard  
- [ ] Cache-aside + invalidate  
- [ ] Biết khi nào strong vs eventual  
- [ ] Kể lại case checkout MiniShop không nhìn tài liệu  

## Tiếp theo (practice)

Báo mình khi đọc xong — sẽ chuyển sang **bài tập thiết kế schema** (ERD + SQL + trade-off) theo từng đề.
