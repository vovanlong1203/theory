# Ngân hàng câu hỏi phỏng vấn — Mid · Database Design · MySQL + PostgreSQL

> Bộ **đầy đủ theo vòng mid**. Mỗi câu có **trả lời ngắn** (ý chính khi nói 30–90 giây).  
> Ôn theo cụm; đừng học vẹt từng chữ.

**Cách dùng:**  
1. Đọc câu → tự trả lời to  
2. So đáp án  
3. Tick ✅ nếu nói được trade-off  

Liên quan: [theory.md](./theory.md) (rút gọn) · [Mid prep](../15-mid-level-prep/theory.md)

---

# A. Khái niệm nền & mô hình dữ liệu

### A1. Database khác DBMS thế nào?
**Đ:** Database = dữ liệu có tổ chức. DBMS = phần mềm quản lý (MySQL Server, Postgres) — query, lock, backup, integrity.

### A2. Schema vs instance?
**Đ:** Schema = cấu trúc (bảng/cột/constraint). Instance = dữ liệu tại một thời điểm.

### A3. Relational model là gì?
**Đ:** Dữ liệu bảng (relation), hàng = tuple, cột = attribute; quan hệ qua khóa; truy vấn khai báo (SQL).

### A4. OLTP vs OLAP?
**Đ:** OLTP = giao dịch nhiều ghi/đọc điểm (order). OLAP = phân tích, scan lớn (warehouse). Schema/index khác nhau; đừng để báo cáo nặng đè OLTP.

### A5. SQL DDL / DML / DCL / TCL?
**Đ:** DDL cấu trúc (`CREATE`); DML dữ liệu (`SELECT/INSERT`); DCL quyền (`GRANT`); TCL giao dịch (`BEGIN/COMMIT`).

### A6. Candidate / Primary / Alternate / Foreign / Composite / Surrogate / Natural key?
**Đ:** Candidate = đủ định danh. PK = candidate chọn chính. Alternate = candidate còn lại (thường UNIQUE). FK trỏ PK/unique bảng khác. Composite = nhiều cột. Surrogate = `id` nhân tạo. Natural = email/sku có nghĩa nghiệp vụ.

### A7. Chọn PK: BIGINT auto-increment vs UUID?
**Đ:** BIGINT tăng dần: đơn giản, InnoDB insert tốt. UUID: tạo phân tán, che sequence; UUID v4 random hại InnoDB. Mid: surrogate số + UNIQUE natural; hoặc UUIDv7/ULID nếu cần phân tán.

### A8. Entity integrity / Referential integrity / Domain integrity?
**Đ:** Entity = có PK. Referential = FK hợp lệ. Domain = kiểu/CHECK/NOT NULL đúng miền giá trị.

### A9. Cardinality 1:1, 1:N, N:N?
**Đ:** 1:1 FK+UNIQUE hoặc PK=FK. 1:N FK phía N. N:N bảng junction.

### A10. Identifying vs non-identifying relationship?
**Đ:** Identifying: PK con chứa FK cha (con phụ thuộc tồn tại). Non-identifying: con có PK riêng, FK chỉ thuộc tính.

### A11. Self-referencing dùng khi nào?
**Đ:** Cây: category `parent_id`, org chart, comment reply. Query sâu: recursive CTE / closure table.

### A12. Polymorphic association — rủi ro?
**Đ:** `target_type + target_id` linh hoạt nhưng **không FK thật**. Team nhỏ/ưu integrity: tách bảng hoặc junction từng loại.

### A13. ERD dùng để làm gì trong PV?
**Đ:** Trao đổi nhanh entities + quan hệ trước khi DDL; thể hiện cardinality và chỗ N:N.

---

# B. Normalization & denormalization

### B1. Update / Insert / Delete anomaly?
**Đ:** Update: sửa nhiều chỗ sót. Insert: không insert được entity chưa có quan hệ. Delete: mất luôn thông tin còn cần.

### B2. Functional dependency?
**Đ:** `A → B`: biết A suy ra B. Ví dụ `user_id → email`.

### B3. 1NF?
**Đ:** Giá trị atomic; không list trong 1 ô; có định danh hàng.

### B4. 2NF?
**Đ:** 1NF + không partial dependency vào một phần khóa ghép.

### B5. 3NF?
**Đ:** 2NF + không transitive dependency (cột không khóa phụ thuộc cột không khóa khác).

### B6. BCNF?
**Đ:** Siết hơn 3NF: mọi determinant là candidate key. Ít gặp hàng ngày; mid biết tên + ý.

### B7. Khi nào dừng ở 3NF?
**Đ:** Hầu hết OLTP. Chỉ denormalize khi đo được đọc chậm / cần snapshot lịch sử.

### B8. Denormalization hợp lệ — ví dụ?
**Đ:** `order_items.unit_price` snapshot; `like_count`; bảng summary dashboard; fan-out timeline.

### B9. Vì sao không chỉ FK `products.price` trên đơn?
**Đ:** Giá đổi sau → đơn cũ sai. Chứng từ cần snapshot.

### B10. Redundancy vs duplication có chủ đích?
**Đ:** Trùng vô tội vạ = xấu. Trùng có kế hoạch cập nhật + source of truth = denormalize hợp lệ.

---

# C. Constraints & patterns schema

### C1. CHECK constraint dùng khi nào?
**Đ:** `price >= 0`, `status IN (…)`. Enforce luật đơn giản trong DB.

### C2. UNIQUE tổ hợp?
**Đ:** `UNIQUE(order_id, product_id)` — 1 SP một dòng/đơn. `UNIQUE(tenant_id, slug)`.

### C3. ON DELETE CASCADE / RESTRICT / SET NULL?
**Đ:** CASCADE xóa con theo cha (cẩn thận). RESTRICT/NO ACTION chặn xóa. SET NULL gán null nếu cho phép.

### C4. Soft delete — ưu/nhược?
**Đ:** Ưu: khôi phục, giữ lịch sử. Nhược: mọi query filter; UNIQUE phức tạp; rác dữ liệu.

### C5. Soft delete + UNIQUE email — Postgres?
**Đ:** `CREATE UNIQUE INDEX … ON users(email) WHERE deleted_at IS NULL`.

### C6. Soft delete + UNIQUE email — MySQL?
**Đ:** Generated column `IF(deleted_at IS NULL, email, NULL)` + UNIQUE (NULL không đụng nhau).

### C7. Optimistic locking?
**Đ:** Cột `version`; update `WHERE id=? AND version=?`; tăng version; 0 row → conflict/retry.

### C8. Pessimistic locking?
**Đ:** `SELECT … FOR UPDATE` trước khi sửa. Hợp đua dày (kho, số dư).

### C9. Idempotency key?
**Đ:** Client/webhook retry; `UNIQUE(idempotency_key)`; lần 2 trả kết quả cũ.

### C10. Outbox pattern?
**Đ:** Insert event outbox cùng TX với nghiệp vụ; worker publish. Tránh mất message sau commit.

### C11. Audit log thiết kế thế nào?
**Đ:** Append-only: actor, action, entity, before/after JSON, thời điểm. Không thay bảng chính.

### C12. Money lưu kiểu gì?
**Đ:** `DECIMAL` hoặc integer **cents** — không `FLOAT`.

### C13. Thời gian: TIMESTAMP vs TIMESTAMPTZ vs DATETIME?
**Đ:** PG: ưu tiên `TIMESTAMPTZ`. MySQL: thường `DATETIME(6)` + UTC convention; `TIMESTAMP` có range/session quirk.

### C14. ENUM vs lookup table vs TEXT+CHECK?
**Đ:** ENUM đổi đau. Lookup linh hoạt. TEXT+CHECK (PG/MySQL 8) cân bằng tốt cho status.

### C15. JSON/JSONB cột khi nào?
**Đ:** Metadata thưa, payload. Không nhồi quan hệ lõi. Field nóng → cột/generated + index.

### C16. EAV — khi nào tránh?
**Đ:** Query chậm, mất constraint kiểu. Tránh trừ khi attribute thật sự động; cân nhắc JSONB có kiểm soát.

### C17. Multi-tenancy 3 cách?
**Đ:** `tenant_id` shared; schema-per-tenant; DB-per-tenant. MVP: shared + kỷ luật filter + index đầu `tenant_id`.

### C18. Hierarchy category — adjacency vs closure?
**Đ:** Adjacency `parent_id` đơn giản. Closure table mạnh đọc subtree; ghi phức tạp hơn.

---

# D. Index & hiệu năng

### D1. Index hoạt động thế nào (B-Tree)?
**Đ:** Cây tìm kiếm log n theo key → con trỏ hàng. Phù hợp `=`, range, sort.

### D2. Ảnh hưởng index lên ghi?
**Đ:** Mỗi INSERT/UPDATE/DELETE cập nhật index → chậm hơn, tốn đĩa.

### D3. Selectivity?
**Đ:** Độ phân biệt giá trị. Email cao → index tốt. Boolean thấp → thường kém nếu đứng một mình.

### D4. Leftmost prefix rule?
**Đ:** `(a,b,c)` dùng cho `(a)`, `(a,b)`, `(a,b,c)` — không tốt cho chỉ `b` hoặc `c`.

### D5. Covering index?
**Đ:** Index đủ cột SELECT → index-only scan, khỏi đọc bảng.

### D6. Partial index (Postgres)?
**Đ:** Index một phần hàng `WHERE status='open'` — nhỏ, đúng hot set. MySQL không có tương đương đầy đủ.

### D7. Functional / expression index?
**Đ:** Index `LOWER(email)` khớp `WHERE LOWER(email)=…`. Cả PG và MySQL 8+ hỗ trợ (cú pháp khác).

### D8. Prefix index MySQL?
**Đ:** `INDEX(col(100))` — tiết kiệm; không thay UNIQUE full value an toàn.

### D9. Full-text MySQL vs tsvector/GIN Postgres?
**Đ:** Cả hai full-text nhưng API/khác model. Search lớn thường tách OpenSearch.

### D10. GIN dùng khi nào (PG)?
**Đ:** JSONB, array, full-text. Không thay B-Tree cho `=` cột số thông thường.

### D11. BRIN (PG)?
**Đ:** Bảng append-only theo thời gian rất lớn — index nhỏ, xấp xỉ.

### D12. FK có index không? PG vs MySQL
**Đ:** MySQL InnoDB thường có/tạo. **Postgres không tự tạo** — dễ quên.

### D13. EXPLAIN nhìn gì?
**Đ:** Scan type, key dùng, rows ước lượng, join type, sort/temp. Seq scan bảng lớn + filter hẹp = nghi thiếu index.

### D14. N+1 problem liên quan DB?
**Đ:** App query 1 + N lần. Fix: join/eager load; đôi khi denormalize/cache.

### D15. `COUNT(*)` chậm — xử lý?
**Đ:** Approximate/counter denormalize; hạn chế count full bảng lớn; điều kiện + index.

### D16. Index không được dùng — nguyên nhân?
**Đ:** Hàm bọc cột, collate lệch, selectivity thấp, thống kê lệch, query không khớp leftmost, OR phức tạp, optimizer chọn scan.

### D17. InnoDB clustered primary key?
**Đ:** Data nằm trong B-Tree PK. Secondary index trỏ PK. PK ngắn tăng dần tốt; UUID v4 kém.

### D18. Postgres lưu hàng thế nào (khác InnoDB)?
**Đ:** Heap + index riêng (không clustered PK mặc định như InnoDB). `CLUSTER` tồn tại nhưng không phải model mặc định.

### D19. Composite index thứ tự cột chọn sao?
**Đ:** Equality cột trước → range sau; cột hay filter + selectivity cao ưu tiên theo query thật.

### D20. Bao nhiêu index là đủ?
**Đ:** Đủ cover top queries; review định kỳ index thừa (không dùng / trùng).

---

# E. Transaction, isolation, concurrency

### E1. Transaction là gì?
**Đ:** Nhóm thao tác all-or-nothing.

### E2. ACID chi tiết + ví dụ checkout?
**Đ:** A trừ kho+order cùng lúc; C không âm stock; I isolation; D commit bền.

### E3. Dirty read?
**Đ:** Đọc data chưa commit.

### E4. Non-repeatable read?
**Đ:** Đọc lại cùng hàng thấy đổi (đã commit).

### E5. Phantom read?
**Đ:** Đọc lại range thấy thêm/bớt hàng.

### E6. Lost update?
**Đ:** Hai TX ghi đè, mất 1 cập nhật.

### E7. Isolation levels chuẩn?
**Đ:** Read Uncommitted → Read Committed → Repeatable Read → Serializable (chặt dần).

### E8. Default Postgres? Default MySQL InnoDB?
**Đ:** PG: Read Committed. MySQL InnoDB: Repeatable Read.

### E9. MVCC là gì?
**Đ:** Nhiều version hàng; đọc không block ghi theo kiểu lock cổ điển. PG và InnoDB đều dùng biến thể MVCC.

### E10. Gap lock / next-key lock (MySQL)?
**Đ:** RR khóa khoảng trống index chống phantom → có thể chặn insert, tăng deadlock. TX ngắn + index đúng.

### E11. Tránh oversell stock?
**Đ:** `UPDATE … SET stock=stock-n WHERE id=? AND stock>=n` + check rowcount; hoặc `FOR UPDATE`.

### E12. `SELECT FOR UPDATE`?
**Đ:** Khóa hàng để đọc-sửa an toàn trong TX.

### E13. `SKIP LOCKED`?
**Đ:** Bỏ qua hàng đang bị khóa — hàng đợi job workers. PG và MySQL 8+ có.

### E14. Serializable Postgres — app phải làm gì?
**Đ:** Có thể lỗi serialization failure → **retry** transaction.

### E15. Deadlock?
**Đ:** Hai TX chờ nhau. DB abort một; app retry. Phòng: lock order ổn định, TX ngắn.

### E16. Long transaction nguy hiểm?
**Đ:** Giữ lock/version lâu, bloat (PG), tăng conflict. Không gọi HTTP bên ngoài trong TX DB.

### E17. Read-your-writes với replica?
**Đ:** Replica lag → đọc primary sau ghi, hoặc session sticky primary.

### E18. Exactly-once có thật không?
**Đ:** Khó xuyên hệ thống. Thực tế: **at-least-once + idempotent** consumer.

### E19. Transfer tiền A→B tránh deadlock?
**Đ:** Lock 2 ví theo `id` tăng dần; double-entry ledger; idempotency key.

### E20. Double-booking phòng?
**Đ:** PG: EXCLUDE range. MySQL: `booking_nights` PK hoặc lock cẩn thận. Accept: update atomic `WHERE status=free`.

---

# F. MySQL cụ thể

### F1. Vì sao production dùng InnoDB không MyISAM?
**Đ:** InnoDB có TX, FK, crash recovery. MyISAM không phù hợp OLTP hiện đại.

### F2. `utf8` vs `utf8mb4`?
**Đ:** `utf8` MySQL cũ 3-byte thiếu emoji/một số ký tự. Luôn `utf8mb4`.

### F3. Collation `ci` ảnh hưởng UNIQUE?
**Đ:** Case-insensitive → `A@x` và `a@x` có thể coi trùng.

### F4. CHECK có enforce không?
**Đ:** MySQL 8.0.16+ enforce thật. Bản cũ từng ignore.

### F5. `AUTO_INCREMENT` gap?
**Đ:** Có thể nhảy số sau rollback/allocate — bình thường, đừng giả sử liên tục tuyệt đối.

### F6. `ON DUPLICATE KEY UPDATE`?
**Đ:** Upsert MySQL. Tương đương ý `ON CONFLICT` Postgres (cú pháp khác).

### F7. Generated column VIRTUAL vs STORED?
**Đ:** VIRTUAL tính khi đọc; STORED lưu đĩa, dễ index.

### F8. Online DDL / gh-ost?
**Đ:** Alter bảng lớn có thể rewrite. Dùng ALGORITHM phù hợp hoặc gh-ost/pt-osc.

### F9. Binlog dùng làm gì?
**Đ:** Replication, CDC, recovery điểm. Ảnh hưởng: schema change phải tương thích replica.

### F10. `EXPLAIN ANALYZE` MySQL 8.0.18+?
**Đ:** Chạy thật + số liệu thời gian (khác EXPLAIN ước lượng).

### F11. BIGINT UNSIGNED PK và FK?
**Đ:** FK phải khớp signed/unsigned với cột cha — lệch kiểu = lỗi tạo FK.

### F12. Index hint bao giờ dùng?
**Đ:** Hiếm; ưu tiên sửa schema/query/stats. Hint là last resort.

---

# G. PostgreSQL cụ thể

### G1. `SERIAL` vs `GENERATED AS IDENTITY`?
**Đ:** Identity chuẩn SQL hơn; khuyến nghị mới. SERIAL vẫn gặp legacy.

### G2. `ON CONFLICT DO NOTHING/UPDATE`?
**Đ:** Upsert Postgres — idempotent insert rất hay dùng.

### G3. EXCLUDE constraint?
**Đ:** Chống overlap (booking) bằng GiST/range — thế mạnh PG khi design lịch.

### G4. `btree_gist`?
**Đ:** Extension cho EXCLUDE kết hợp equality + range.

### G5. TOAST?
**Đ:** Giá trị lớn (TEXT/JSONB) lưu out-of-line — biết khi thiết kế cột rất lớn.

### G6. Vacuum / autovacuum?
**Đ:** Dọn dead tuples sau MVCC update/delete. Update nóng nhiều → bloat nếu vacuum không kịp.

### G7. `CREATE INDEX CONCURRENTLY`?
**Đ:** Tạo index không lock ghi lâu; không nằm trong TX block thông thường.

### G8. RLS (Row Level Security)?
**Đ:** Policy lọc hàng theo context (tenant). Bổ sung app filter, không thay auth đúng.

### G9. Extension hay gặp?
**Đ:** `pgcrypto`, `uuid-ossp`/`pg_uuidv7`, `btree_gist`, `pg_trgm`, PostGIS.

### G10. `LISTEN/NOTIFY`?
**Đ:** Pub/sub nhẹ trong DB — không thay message queue lớn.

### G11. CTE / recursive CTE?
**Đ:** Query cây category, genealogy lot — hay hỏi mid.

### G12. `JSONB` vs `JSON`?
**Đ:** JSONB binary, index/query tốt hơn; thường chọn JSONB.

### G13. Nulls trong UNIQUE Postgres?
**Đ:** Nhiều NULL thường được phép (NULL distinct). Partial unique xử lý soft-delete sạch hơn.

### G14. Hot update / FILLFACTOR?
**Đ:** Nâng cao; mid biết update nhiều gây bloat là đủ trừ khi JD DBA.

---

# H. So sánh MySQL ↔ PostgreSQL (câu hay hỏi mid)

### H1. Liệt kê 7 khác biệt ảnh hưởng design
**Đ:** (1) Partial unique/index (2) EXCLUDE (3) FK auto-index (4) Clustered PK InnoDB (5) JSONB vs JSON (6) Isolation default RC vs RR (7) TIMESTAMPTZ vs DATETIME UTC.

### H2. Khi nào chọn PG?
**Đ:** Constraint phức tạp, overlap, JSONB/GIN, PostGIS, RLS, SQL phức tạp.

### H3. Khi nào chọn MySQL?
**Đ:** Chuẩn org/client, ops quen, web commerce CRUD, insert PK tăng dần dày.

### H4. Portable schema chiến lược?
**Đ:** Logical chung; DDL tách; tránh phụ thuộc EXCLUDE/ARRAY nếu bắt buộc 2 engine; dùng `booking_nights` portable.

### H5. Upsert hai bên?
**Đ:** PG `ON CONFLICT`; MySQL `ON DUPLICATE KEY` / `INSERT IGNORE` tùy case.

### H6. Boolean?
**Đ:** PG kiểu BOOLEAN thật; MySQL TINYINT(1).

### H7. Return hàng sau insert?
**Đ:** PG `RETURNING *`. MySQL: `LAST_INSERT_ID()` hoặc 8.0.21+ hạn chế hơn tùy phiên bản/feature.

### H8. Full outer join?
**Đ:** PG có. MySQL historically không (cần emulate UNION) — biết khi viết SQL portable.

---

# I. Scale, cache, kiến trúc quanh DB

### I1. Cache-aside?
**Đ:** App đọc cache → miss → DB → set cache. Ghi: invalidate/update.

### I2. Cache stampede?
**Đ:** Nhiều request miss cùng lúc đập DB. Mitigate: lock/singleflight, stale-while-revalidate, TTL jitter.

### I3. Cache consistency?
**Đ:** TTL chấp nhận stale; hoặc invalidate khi ghi. Không cache source of truth tiền/kho.

### I4. Read replica lợi/hại?
**Đ:** Lợi: scale đọc. Hại: lag, phức tạp failover.

### I5. Vertical vs horizontal scaling?
**Đ:** Vertical = máy lớn. Horizontal = replica/shard.

### I6. Partition vs shard?
**Đ:** Partition trong một DB (range thời gian). Shard = nhiều node, app/routing phức tạp.

### I7. Shard key chọn sao?
**Đ:** Theo access chính (`user_id`); tránh hotspot; chấp nhận mất join xuyên shard.

### I8. Khi nào chưa nên shard?
**Đ:** Chưa đo hết vertical + replica + cache + tối ưu query.

### I9. CQRS ý tưởng?
**Đ:** Tách model đọc/ghi. Write DB chuẩn hóa; read model denormalize.

### I10. Event sourcing vs audit table?
**Đ:** Event sourcing: state = replay events (phức tạp). Audit table: log kèm state hiện tại — đủ hầu hết nghiệp vụ.

### I11. Connection pool?
**Đ:** Tránh mở connection/request; PgBouncer/Pool bên app. Burst connection làm DB chết.

### I12. Timeout / statement_timeout?
**Đ:** Chặn query runaway. Mid biết set khi thiết kế API.

### I13. Backpressure khi ghi spikey?
**Đ:** Queue + worker batch; rate limit; không để spike đập thẳng DB không kiểm soát.

### I14. Hot row problem?
**Đ:** Nhiều TX update cùng 1 hàng (counter toàn cục). Giải: sharding counter, queue, approximate.

### I15. CDN vs DB cache?
**Đ:** CDN static/edge. Redis/app cache dữ liệu động gần DB.

---

# J. Migration, vận hành schema

### J1. Expand-contract migration?
**Đ:** Thêm mới → backfill → chuyển đọc/ghi → xóa cũ. An toàn production.

### J2. Breaking change schema?
**Đ:** Drop/rename cột đang dùng; đổi nghĩa cột; siết NOT NULL khi còn null. Tránh deploy lệch app/DB.

### J3. Zero-downtime migration nguyên tắc?
**Đ:** Tương thích ngược tạm; migrate nhỏ; monitor lock/replication lag.

### J4. Backfill lớn?
**Đ:** Batch theo id; sleep; tránh một TX update triệu hàng; theo dõi replica.

### J5. Schema trong git?
**Đ:** Migration files (Flyway/Liquibase/golang-migrate/Rails/Django/Laravel) — source of truth thay “sửa tay prod”.

---

# K. Bảo mật & compliance (mid hay bị hỏi nhẹ)

### K1. SQL injection liên quan design?
**Đ:** Dùng prepared statement/ORM bind. Không nối string. Quyền DB least privilege.

### K2. PII lưu thế nào?
**Đ:** Tách bảng nhạy cảm; mã hóa cột/app; hạn chế log; retention. Nhật: 個人情報; EU: GDPR.

### K3. Password lưu?
**Đ:** Hash mạnh (bcrypt/argon2) — không plaintext, không reversible encrypt thay hash.

### K4. Quyền DB cho app?
**Đ:** Chỉ DML cần thiết; không dùng root; tách user migration vs runtime.

---

# L. Whiteboard / case study (nêu khung)

### L1. E-commerce / Shopee thu nhỏ
**Đ:** users, products, carts, orders, order_items(snapshot), payments(idempotency). TX trừ kho. Index user+created_at. Cache catalog.

### L2. Booking khách sạn
**Đ:** rooms/bookings + chống overlap (EXCLUDE hoặc booking_nights). Payment. Calendar query theo range.

### L3. URL shortener
**Đ:** short_code UNIQUE, long_url, optional user, expire. Click counter/events. Gen code base62.

### L4. Instagram/Twitter feed
**Đ:** follows, posts, likes, hybrid fan-out, like_count, timeline_entries. Celebrity pull.

### L5. Uber/Lyft
**Đ:** trips state machine, offers, accept atomic, Redis GEO location, fare snapshot.

### L6. Chat/Slack
**Đ:** conversations, members, messages cursor index, unread_count, DM pair canonical. WS+Redis realtime.

### L7. Food delivery
**Đ:** restaurant/menu/modifiers, orders status pipeline, driver assign, coupon redemption TX, geo.

### L8. SaaS multi-tenant task
**Đ:** tenants, memberships, projects, tasks+tenant_id, labels M2N, audit. Index (tenant_id,…).

### L9. Subscription billing (Stripe-like)
**Đ:** plans, subscriptions, usage_events, invoices, provider_events UNIQUE event_id, feature flags theo plan.

### L10. Ví / transfer
**Đ:** wallets balance, ledger double-entry, lock order, idempotency, invariants test.

### L11. Kho / ERP nhỏ
**Đ:** warehouse_stocks + movements ledger, transfer atomic, reservation, FOR UPDATE.

### L12. Learning platform (Udemy)
**Đ:** courses/sections/lessons, enrollments unique, lesson_progress, reviews 1/user/course.

### L13. Job board / matching
**Đ:** companies, jobs, applications unique(job,user), status pipeline, search indexes.

### L14. Notification system
**Đ:** notifications(user_id, created_at) index; unread counter; fanout; Redis list recent optional.

### L15. Rate limiting trong DB?
**Đ:** Có thể bảng counters theo window — thường Redis tốt hơn cho hot path.

### L16. Like button scale
**Đ:** likes PK(user,post) + update like_count cùng TX; cache count; shard nếu nóng cực đại.

### L17. Search sản phẩm
**Đ:** OLTP Postgres/MySQL + search engine đồng bộ bất đồng bộ (outbox).

### L18. File/image upload metadata
**Đ:** DB lưu URL/metadata; file ở S3/GCS — không BLOB lớn trong DB trừ case đặc biệt.

### L19. Leaderboard
**Đ:** Redis ZSET hot; DB persistence định kỳ hoặc write-through tùy consistency.

### L20. Capstone tự chọn — checklist trả lời
**Đ:** assumptions → ERD → constraints → indexes → critical TX → cache/replica → engine choice → risks.

---

# M. Câu hỏi hành vi / kinh nghiệm (kèm technical)

### M1. Slow query bạn xử lý thế nào?
**Đ:** STAR: đo → EXPLAIN → thiếu/sai index hoặc query → fix → so p95.

### M2. Từng gây outage liên quan DB?
**Đ:** Thành thật + lesson (migration lock, thiếu index prod, connection storm).

### M3. Review schema đồng nghiệp bạn nhìn gì?
**Đ:** PK/FK/unique, snapshot tiền, index theo API, soft-delete, tenant, race, migration an toàn.

### M4. Ưu tiên index hay normalize khi conflict?
**Đ:** Đúng nghiệp vụ trước; đo query; denormalize/index theo evidence.

### M5. Tranh luận ORM vs raw SQL?
**Đ:** ORM tăng tốc CRUD; raw/SQL builder cho query nóng/complex; tránh N+1.

---

# N. Câu hỏi “bẫy” / follow-up mid

### N1. “Thêm index là luôn nhanh hơn?”
**Đ:** Không — ghi chậm hơn; index sai không giúp; có thể không được chọn.

### N2. “Normalize hết có phải best practice?”
**Đ:** Không — chứng từ cần snapshot; read path đôi khi denormalize.

### N3. “Microservices → mỗi service một DB — transaction phân tán?”
**Đ:** Không còn ACID xuyên suốt dễ dàng → saga/outbox/eventual. Đừng tách sớm.

### N4. “Dùng Mongo cho linh hoạt schema?”
**Đ:** Chỉ khi access pattern document-fit. Quan hệ/constraint mạnh → relational.

### N5. “Serializable everywhere?”
**Đ:** An toàn nhưng conflict/retry/latency — chọn theo chỗ cần.

### N6. “Xóa user CASCADE mọi thứ?”
**Đ:** Thường không — mất audit/order history. Soft delete hoặc anonymize PII.

### N7. “SELECT * ổn không?”
**Đ:** Không cho API nóng — thừa I/O, phá covering index.

### N8. “Nullable UNIQUE cột?”
**Đ:** Nhiều NULL thường OK; ý nghĩa nghiệp vụ phải rõ (MySQL/PG đều cần hiểu NULL).

### N9. “Foreign key có chậm không — bỏ hết?”
**Đ:** Có chi phí; bỏ hết = integrity đẩy hết app — dễ bug. Mid giữ FK trừ khi scale cực hạn có lý do.

### N10. “Một bảng events JSON đủ mọi thứ?”
**Đ:** Mất query/constraint; khó báo cáo. Event log + bảng state vẫn cần.

---

# O. Mini quiz đúng/sai (tự check)

| # | Câu | Đáp |
|---|-----|-----|
| O1 | Postgres tự tạo index cho mọi FK | **Sai** |
| O2 | MySQL InnoDB data clustered theo PK | **Đúng** |
| O3 | UUID v4 luôn tốt làm PK InnoDB | **Sai** |
| O4 | Partial unique có native trên MySQL như PG | **Sai** |
| O5 | `FLOAT` ổn cho tiền | **Sai** |
| O6 | Cache Redis thay được transaction trừ kho | **Sai** |
| O7 | Leftmost: `(a,b)` hỗ trợ tốt `WHERE b=?` | **Sai** |
| O8 | Idempotency cần UNIQUE/constraint | **Đúng** |
| O9 | Read replica luôn đọc được data vừa ghi | **Sai** |
| O10 | EXCLUDE là thế mạnh Postgres cho overlap | **Đúng** |
| O11 | Default isolation MySQL InnoDB là Read Committed | **Sai** (là RR) |
| O12 | Snapshot giá order là denormalize hợp lệ | **Đúng** |
| O13 | `utf8mb4` nên dùng MySQL | **Đúng** |
| O14 | Shard trước khi tối ưu query luôn đúng | **Sai** |
| O15 | Outbox giúp publish tin cậy sau commit DB | **Đúng** |

---

# P. Bộ “hỏi hết trong 1 buổi mock” (ưu tiên nếu thiếu thời gian)

1. PK BIGINT vs UUID (InnoDB)  
2. 3NF + ví dụ denormalize  
3. Soft-delete unique — **cả 2 engine**  
4. Composite index leftmost  
5. FK index PG vs MySQL  
6. ACID + oversell SQL  
7. Isolation default 2 engine  
8. Idempotency webhook  
9. Double-booking 2 engine  
10. JSON index 2 engine  
11. Cache-aside + rủi ro  
12. Replica lag  
13. Outbox  
14. Whiteboard ecommerce  
15. Whiteboard 1 trong: feed / chat / booking  
16. Chọn MySQL hay PG cho đề vừa vẽ — vì sao  
17. Migration expand-contract  
18. Deadlock xử lý  
19. Money type  
20. Khi nào shard  

---

# Thống kê bộ này

| Cụm | Số câu (대략) |
|-----|----------------|
| A Nền tảng | 13 |
| B Normalize | 10 |
| C Constraints/patterns | 18 |
| D Index | 20 |
| E Transaction | 20 |
| F MySQL | 12 |
| G Postgres | 14 |
| H So sánh | 8 |
| I Scale | 15 |
| J Migration | 5 |
| K Security | 4 |
| L Case whiteboard | 20 |
| M Hành vi | 5 |
| N Bẫy | 10 |
| O Đúng/sai | 15 |
| **Tổng nội dung ôn** | **~180+ ý hỏi** |

---

Xong bộ P (20 câu) trôi chảy + random 30 câu từ A–N = sẵn sàng vòng DB mid dual-engine.
