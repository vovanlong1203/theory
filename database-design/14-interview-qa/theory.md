# 14 — Câu hỏi phỏng vấn Database Design + MySQL/PostgreSQL

> **Ngân hàng đầy đủ (~180 câu + đáp án):** [full-question-bank.md](./full-question-bank.md)  
> File này là bản **rút gọn theo 6 cụm** để ôn nhanh.

Phỏng vấn thường **không** hỏi thuộc lòng cú pháp. Họ tập trung 6 cụm sau:

| Cụm | Tỷ lệ hay gặp | Họ đang kiểm tra |
|-----|----------------|------------------|
| **1. Thiết kế schema / modeling** | Rất cao | ERD, quan hệ, normalize |
| **2. Index & hiệu năng query** | Rất cao | Access pattern, EXPLAIN mindset |
| **3. Transaction / concurrency** | Cao | ACID, race, lock |
| **4. MySQL vs PostgreSQL / engine** | Trung–cao | Biết tool mình dùng |
| **5. Scale quanh DB** | Cao (mid/senior) | Cache, replica, shard |
| **6. Case thực tế (whiteboard)** | Cao | Tư duy end-to-end |

Dưới đây: câu hỏi → **câu trả lời mẫu** (nói 1–2 phút). Học ý, đừng học vẹt từng chữ.

---

# Cụm 1 — Thiết kế schema / modeling

## Q1. Primary key chọn gì? UUID hay auto-increment?

**Trả lời:**  
Tùy access pattern và engine.

- **BIGINT identity / AUTO_INCREMENT:** đơn giản, index gọn, InnoDB insert tuần tự tốt. Phù hợp monolith 1 DB.
- **UUID:** tạo được ở app/nhiều service trước khi insert; lộ ít hơn sequence. Nhược: UUID v4 random làm InnoDB page split; index to hơn.
- Thực tế hay dùng: **surrogate PK số** + natural key `UNIQUE` (email, sku). Hoặc **ULID/UUIDv7** nếu cần phân tán mà vẫn sort theo thời gian.

---

## Q2. 1-N và N-N model thế nào?

**Trả lời:**  
- **1-N:** FK nằm ở phía nhiều. Ví dụ `orders.user_id → users.id`.  
- **N-N:** bảng trung gian (junction). Ví dụ `product_tags(product_id, tag_id)` PK composite; có thể thêm cột `created_at` nếu quan hệ mang thuộc tính.

---

## Q3. Normalization là gì? Đưa về 3NF để làm gì? Khi nào denormalize?

**Trả lời:**  
Normalize giảm trùng lặp và anomaly (update/insert/delete).

- **1NF:** giá trị atomic  
- **2NF:** không partial dependency (với khóa ghép)  
- **3NF:** không transitive dependency  

**Denormalize** khi đọc nóng cần tránh join/COUNT: snapshot giá trên `order_items`, `like_count` trên post, read model báo cáo. Phải có **source of truth** và cách cập nhật (app/trigger/job).

---

## Q4. Vì sao order line phải snapshot giá sản phẩm?

**Trả lời:**  
Giá catalog đổi theo thời gian. Đơn hàng là **chứng từ lịch sử** — phải giữ đúng số tiền lúc mua. Lưu `unit_price` (và thường `product_name`) trên `order_items`, không chỉ FK sang `products.price`.

---

## Q5. Soft delete là gì? Ảnh hưởng UNIQUE thế nào?

**Trả lời:**  
Đánh dấu `deleted_at` thay vì xóa cứng để giữ lịch sử/FK.

Vấn đề: `UNIQUE(email)` chặn tạo lại email đã soft-delete.

- **Postgres:** partial unique `WHERE deleted_at IS NULL`  
- **MySQL:** generated column chỉ điền email khi active + UNIQUE  

Mọi query list phải filter `deleted_at IS NULL`.

---

## Q6. Multi-tenant thiết kế thế nào?

**Trả lời:**  
MVP phổ biến: **shared DB + cột `tenant_id`**, index dẫn đầu `(tenant_id, …)`, mọi query bắt buộc filter tenant. Unique theo tenant: `UNIQUE(tenant_id, slug)`.

Cách khác: schema-per-tenant / DB-per-tenant khi cần isolation mạnh (đắt vận hành).

Bổ sung Postgres: RLS. App vẫn phải set tenant context đúng.

---

# Cụm 2 — Index & query

## Q7. Index là gì? Có phải index mọi cột không?

**Trả lời:**  
Index cấu trúc phụ (thường B-Tree) giúp tìm/filter/sort không full scan. Đổi lại: tốn đĩa + chậm ghi.

**Không** index mọi cột. Index theo **query thật**, ưu tiên cột filter/join/order có selectivity tốt. Quá nhiều index = write chậm, planner rối.

---

## Q8. Composite index `(a, b)` — query `WHERE b = ?` có dùng được không?

**Trả lời:**  
Thường **không hiệu quả** (leftmost prefix). Index `(a,b)` hỗ trợ `(a)`, `(a,b)` — không hỗ trợ tốt chỉ `b`. Nếu query chính theo `b` → cần index `(b)` hoặc đổi thứ tự.

---

## Q9. Covering index là gì?

**Trả lời:**  
Index chứa đủ cột query cần → DB trả lời từ index, khỏi đọc bảng chính (index-only scan). Ví dụ query `(user_id, created_at, status)` → index gồm cả 3. Trade-off: index to hơn, ghi chậm hơn.

---

## Q10. FK có tự có index không?

**Trả lời:**  
- **MySQL InnoDB:** thường tạo/yêu cầu index phía referencing.  
- **PostgreSQL:** **không** tự tạo — dễ quên → join/delete cha chậm hoặc lock nặng. Design review luôn check index FK.

---

## Q11. `EXPLAIN` nhìn gì?

**Trả lời:**  
Xem plan có **Seq/Table scan** trên bảng lớn không, có dùng đúng index không, join type (nested loop/hash), rows ước lượng. Mục tiêu: filter hẹp đi theo index, tránh scan full + sort nặng không cần.

---

## Q12. InnoDB clustered index ảnh hưởng design thế nào?

**Trả lời:**  
Dữ liệu hàng nằm trong B-Tree PK. PK tăng dần (BIGINT) insert tốt; UUID v4 random gây page split. Secondary index trỏ về giá trị PK → PK dài làm mọi secondary index phình. Vì vậy InnoDB hay chọn PK ngắn ổn định.

---

# Cụm 3 — Transaction / concurrency

## Q13. ACID là gì? Ví dụ đặt hàng.

**Trả lời:**  
- **Atomicity:** trừ kho + tạo order cùng thành công hoặc cùng hủy  
- **Consistency:** không âm stock nếu có rule  
- **Isolation:** hai user không “thấy nửa chừng” nhau tùy level  
- **Durability:** commit rồi vẫn còn sau crash  

---

## Q14. Dirty / Non-repeatable / Phantom / Lost update?

**Trả lời:**  
- **Dirty read:** đọc data chưa commit  
- **Non-repeatable:** đọc lại cùng hàng thấy giá trị đã đổi (committed)  
- **Phantom:** đọc lại range thấy thêm/bớt hàng  
- **Lost update:** hai transaction ghi đè mất 1 bản cập nhật  

---

## Q15. Default isolation Postgres vs MySQL? Ảnh hưởng gì?

**Trả lời:**  
- **Postgres:** Read Committed  
- **MySQL InnoDB:** Repeatable Read (có next-key/gap lock)  

MySQL RR có thể khóa “chặt” hơn → dễ deadlock hơn với insert range. Trừ kho vẫn nên `UPDATE … WHERE stock >= ?` hoặc `FOR UPDATE`, transaction ngắn.

---

## Q16. Làm sao tránh oversell / bán âm kho?

**Trả lời:**  
Trong 1 transaction:

```sql
UPDATE products SET stock = stock - :qty
WHERE id = :id AND stock >= :qty;
```

Kiểm tra rowcount = 1. Hoặc `SELECT … FOR UPDATE` rồi update. Không dựa cache làm source of truth cho stock.

---

## Q17. Idempotency key dùng khi nào?

**Trả lời:**  
Client/webhook retry (thanh toán, tạo order). Lưu `idempotency_key UNIQUE`; lần 2 trả kết quả cũ, không trừ tiền/tạo chứng từ lần nữa. Bảng `provider_events(event_id PRIMARY KEY)` cho webhook Stripe-like.

---

## Q18. Optimistic vs pessimistic locking?

**Trả lời:**  
- **Optimistic:** cột `version`; `UPDATE … WHERE version = :old`; 0 row → conflict, retry. Hợp conflict hiếm.  
- **Pessimistic:** `FOR UPDATE` khóa trước. Hợp kho/ghế/số dư đua nhiều.

---

## Q19. Deadlock xử lý thế nào?

**Trả lời:**  
DB phát hiện và abort 1 transaction. App **retry**. Phòng tránh: khóa theo thứ tự ổn định (ví dụ `ORDER BY wallet_id`), transaction ngắn, index đúng để không khóa rộng.

---

# Cụm 4 — MySQL vs PostgreSQL

## Q20. Khác biệt lớn khi thiết kế schema?

**Trả lời (chọn 4–5 ý):**  
1. Postgres có **partial unique/index**, MySQL không (dùng generated column).  
2. Postgres có **EXCLUDE** (chống overlap booking); MySQL dùng bảng ngày/`booking_nights`.  
3. Postgres FK **không** tự index; MySQL InnoDB có.  
4. InnoDB **clustered PK**; Postgres heap + indexes.  
5. JSON: Postgres **JSONB+GIN**; MySQL JSON + generated/functional index.  
6. Isolation default khác (RC vs RR).  
7. Thời gian: Postgres `TIMESTAMPTZ`; MySQL hay `DATETIME` + UTC convention.

---

## Q21. Khi nào chọn PostgreSQL? Khi nào MySQL?

**Trả lời:**  
- **Postgres:** constraint phức tạp, booking overlap, JSONB nặng, PostGIS, RLS, SQL phức tạp.  
- **MySQL:** chuẩn team/client sẵn có, web/LAMP quen, commerce CRUD, ops đang MySQL.  

Không có “luôn hơn” — chọn theo constraint nghiệp vụ + hệ sinh thái team.

---

## Q22. Chống double-booking trên Postgres và MySQL?

**Trả lời:**  
- **Postgres:** `daterange` + `EXCLUDE USING gist`.  
- **MySQL:** insert từng đêm vào `booking_nights(room_id, stay_date)` PK — trùng PK = overlap; hoặc lock cẩn thận trong app.

---

# Cụm 5 — Scale quanh DB

## Q23. Cache Redis đặt ở đâu? Rủi ro?

**Trả lời:**  
Cache-aside: đọc cache → miss thì DB → set cache. Ghi DB thì invalidate/update key.

Rủi ro: stale data, stampede, dùng cache cho tiền/kho (sai). Cache cho product page/session OK; checkout stock đọc DB + transaction.

---

## Q24. Read replica giải quyết gì? Vấn đề gì?

**Trả lời:**  
Tăng throughput đọc, tách báo cáo khỏi primary. Vấn đề: **replication lag** → user vừa ghi có thể đọc replica chưa thấy (read-your-writes). Giải pháp: đọc primary cho dữ liệu vừa ghi, hoặc sticky session.

---

## Q25. Khi nào shard? Shard key chọn sao?

**Trả lời:**  
Khi một primary + replica + cache **không còn đủ** write/size — đo thật rồi mới shard.

Shard key theo access chính (ví dụ `user_id`). Tránh hotspot (mọi traffic 1 key). Đánh đổi: mất join/transaction xuyên shard dễ dàng → thường redesign theo aggregate.

---

## Q26. Outbox pattern là gì?

**Trả lời:**  
Ghi nghiệp vụ + event vào bảng `outbox` **cùng transaction**. Worker publish ra queue rồi đánh dấu. Tránh mất message (commit DB xong publish fail) hoặc publish trước commit.

---

## Q27. Vertical vs horizontal scaling DB?

**Trả lời:**  
- **Vertical:** máy mạnh hơn — đơn giản, có trần.  
- **Horizontal:** replica (đọc) / shard (đọc-ghi) — phức tạp hơn về consistency và vận hành.

---

# Cụm 6 — Case whiteboard (hay bị hỏi)

## Q28. Thiết kế DB cho Instagram/Twitter feed?

**Trả lời khung:**  
Entities: users, follows, posts, likes, comments.  
Feed: fan-out on write (timeline inbox) vs fan-out on read vs **hybrid** (celebrity pull).  
Denormalize `like_count`. Index `(author_id, created_at)`, timeline `(user_id, created_at)`.  
Scale: Cassandra/Redis cho timeline khi lớn; media ở object storage.

---

## Q29. Thiết kế DB cho Shopee/e-commerce checkout?

**Trả lời khung:**  
users, products, carts, orders, order_items (snapshot giá), payments (`idempotency_key`).  
Checkout transaction: lock/trừ stock + tạo order + clear cart.  
Index `(user_id, created_at)` orders; `(category_id, price)` products.  
Scale: cache catalog; stock không tin cache; replica cho đọc lịch sử.

---

## Q30. Thiết kế DB cho Uber trip?

**Trả lời khung:**  
trips state machine, trip_offers, payments, ratings.  
Accept: `UPDATE trips SET driver_id=… WHERE status=requested AND driver_id IS NULL`.  
Location realtime: **Redis GEO**, không ghi Postgres mỗi giây.  
Fare snapshot lúc complete.

---

## Q31. URL shortener schema?

**Trả lời khung:**  
`urls(id, short_code UNIQUE, long_url, user_id, created_at, expire_at)`.  
`short_code` unique index. Counter click: bảng events hoặc counter denormalize + Redis.  
ID generation: base62 từ snowflake/sequence.

---

## Q32. Chat/messaging schema?

**Trả lời khung:**  
conversations, members, messages `(conversation_id, created_at, id)` index cursor.  
DM: canonical pair `(user_low, user_high)` unique.  
Unread: `unread_count` trên membership, không `COUNT(*)` mỗi lần.  
Realtime: WS + Redis pub/sub; Postgres nguồn sự thật.

---

## Q33. Migration schema production an toàn?

**Trả lời:**  
Expand → migrate/backfill → contract.  
Thêm cột/bảng mới trước; app ghi song song nếu cần; backfill batch; bỏ cột cũ sau.  
Tránh một PR vừa drop cột vừa deploy app còn phụ thuộc. Index lớn: Postgres `CREATE INDEX CONCURRENTLY`; MySQL online DDL/`gh-ost`.

---

# Câu hỏi hành vi / kinh nghiệm hay kèm theo

## Q34. Bạn từng xử lý slow query thế nào?

**Khung trả lời STAR:**  
Situation → nhìn EXPLAIN → thiếu index/composite sai thứ tự → thêm index/sửa query → đo p95 giảm. Nêu số liệu nếu có.

## Q35. Từng bị mất dữ liệu / double charge chưa? Lesson?

**Khung:** thiếu idempotency / race stock → thêm unique key + transaction + test concurrent.

---

# Cách trả lời cho “ghi điểm”

1. **Nêu trade-off** (không chỉ 1 đáp án tuyệt đối).  
2. **Nói access pattern trước** rồi mới bảng/index.  
3. **Nhắc concurrency** ở mọi luồng tiền/kho/ghế.  
4. **Phân biệt logical design vs DDL engine**.  
5. Nếu không chắc: nói giả định (“em giả sử QPS…, 1 region…”).

---

# Checklist ôn nhanh trước phỏng vấn (1 ngày)

- [ ] 3NF + 1 ví dụ denormalize  
- [ ] Composite index leftmost  
- [ ] ACID + oversell SQL  
- [ ] Idempotency / webhook  
- [ ] 5 khác biệt MySQL–Postgres  
- [ ] Cache + replica lag  
- [ ] Whiteboard: ecommerce + 1 đề social/chat  

---

# Mini mock (tự hỏi to)

1. Design schema booking khách sạn + chống double-book.  
2. `UNIQUE(email)` với soft delete — Postgres và MySQL.  
3. Index cho “đơn của user, mới nhất trước”.  
4. Webhook thanh toán gửi 3 lần.  
5. Khác biệt InnoDB PK vs Postgres.  

Làm được 5 câu trên trôi chảy = cover phần lớn vòng technical DB mid-level.
