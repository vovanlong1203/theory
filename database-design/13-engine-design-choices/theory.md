# 13 — Chọn MySQL vs PostgreSQL khi thiết kế

Chương chốt: đưa kiến thức engine vào **quyết định schema** và cách viết design doc.

---

## 1. Câu hỏi quyết định (trả lời trước khi chọn)

1. Constraint nào **bắt buộc enforce trong DB**? (overlap, partial unique, RLS…)  
2. Team / công ty đang vận hành engine nào?  
3. Có geo / full-text / JSON query nặng không?  
4. Pattern ghi: append-only lớn, hay update hàng nóng?  
5. Cloud managed sẵn có (RDS, Cloud SQL, Aurora, AlloyDB, Supabase…)?  
6. Cần portable giữa 2 engine không? (thường: **không** — chọn 1)

---

## 2. Ma trận chọn nhanh

| Tình huống | Chọn | Vì sao |
|------------|------|--------|
| Booking overlap, soft-delete unique sạch, genealogy CTE phức tạp | **PostgreSQL** | EXCLUDE, partial index, SQL mạnh |
| SaaS multi-tenant + có thể RLS | **PostgreSQL** | RLS chín hơn |
| Legacy PHP/Java shop đang MySQL, CRUD commerce | **MySQL** | Chi phí đổi stack cao |
| Insert cực dày, PK tăng dần, read replica quen thuộc | **MySQL InnoDB** hoặc PG đều được — đo thực tế |
| PostGIS / GIS nghiêm túc | **PostgreSQL** | |
| JSONB làm secondary model | **PostgreSQL** | |
| Tổ chức chuẩn hóa MySQL (nhiều corp Nhật vẫn MySQL/Oracle) | **MySQL** hoặc theo chuẩn khách | JD thắng lý thuyết |

> Outsource Nhật: hỏi khách **MySQL hay PostgreSQL hay Oracle** trước khi design DDL chi tiết.

---

## 3. Portable design — khi buộc support cả hai

Viết **logical model** chung, **DDL tách**:

```
design/
  logical.md          # ERD, rules
  ddl/postgres.sql
  ddl/mysql.sql
```

### Nên dùng chung

- Bảng/cột/FK/UNIQUE “cổ điển”  
- `DECIMAL` tiền  
- `BIGINT` PK  
- Index B-Tree `(user_id, created_at)`  
- Optimistic `version`  
- Idempotency key UNIQUE  
- Soft delete cột `deleted_at`  

### Tránh nếu cần portable

| Tính năng | PG | MySQL |
|-----------|----|-------|
| Partial unique / index | Có | Không / workaround |
| EXCLUDE | Có | Không |
| `TIMESTAMPTZ` | Có | Không tương đương sạch |
| `JSONB` + GIN | Có | JSON khác |
| `ARRAY` | Có | Không |
| `RETURNING` | Có | MySQL 8.0.21+ hạn chế hơn |
| `ON CONFLICT` | Có | `INSERT … ON DUPLICATE KEY` |
| `SKIP LOCKED` | Có | Có (8.0+) |
| Boolean thật | Có | TINYINT |
| Identity syntax | `GENERATED AS IDENTITY` | `AUTO_INCREMENT` |

### Pattern thay thế portable

| Luật nghiệp vụ | Portable approach |
|----------------|-------------------|
| Không chồng lịch | Bảng `booked_dates(room_id, stay_date)` PK |
| Email unique khi active | App enforce + job verify; hoặc generated column MySQL / partial unique PG (DDL lệch) |
| Upsert | Hai cú pháp khác nhau trong repository |

---

## 4. Design doc — mục “Database” mẫu

```markdown
## Database
- Engine: PostgreSQL 16
- Why: need EXCLUDE for booking + partial unique soft-delete
- Isolation: Read Committed; inventory uses UPDATE … WHERE stock >=
- Extensions: btree_gist
- Non-goals: MySQL compatibility
```

Hoặc:

```markdown
- Engine: MySQL 8.4 InnoDB utf8mb4
- Why: client standard + team ops
- PK strategy: BIGINT AUTO_INCREMENT (avoid UUID PK)
- Soft-delete unique: generated column pattern
```

---

## 5. Cùng một bài tập — checklist “đổi engine”

Khi làm MiniShop / Booking trên cả 2:

1. Viết logical rules (bullet)  
2. DDL Postgres  
3. DDL MySQL  
4. Liệt kê rule nào **chỉ enforce được ở một bên**  
5. Bù bằng app/trigger ở bên còn lại  

Đây là bài lab 18.

---

## 6. Hiểu “sâu đủ” nghĩa là gì?

Bạn **đủ sâu để thiết kế** khi:

- [ ] Chọn được kiểu tiền, thời gian, PK có lý do  
- [ ] Biết constraint nào engine enforce giúp bạn  
- [ ] Viết được trừ kho / book slot đúng isolation  
- [ ] Đặt index theo clustered (MySQL) vs heap+index (PG) mindset  
- [ ] Giải thích được 3 khác biệt làm DDL lệch  
- [ ] Không copy mù `EXCLUDE` vào MySQL hay `AUTO_INCREMENT` vào PG  

Bạn **chưa cần** thuộc:

- Tuning `shared_buffers` / `innodb_buffer_pool` chi tiết  
- Tự build HA cluster  
(học khi làm ops/DBA)

---

## 7. Lộ trình thực hành đề xuất

| Ngày | Việc |
|------|------|
| 1–2 | Đọc ch.10–12 + cài Docker Postgres + MySQL |
| 3 | Lab 18 phần A–B (kiểu dữ liệu + unique soft-delete) |
| 4 | Lab 18 phần C (booking overlap 2 cách) |
| 5 | Làm lại bài 01 MiniShop: 2 file DDL |
| 6 | Làm bài 02 Booking trên PG (EXCLUDE) + MySQL (booking_nights) |

## Checklist chương 13

- [ ] Viết được đoạn “Why this engine” trong design doc  
- [ ] Liệt kê 5 thứ không portable  
- [ ] Biết khi nào chấp nhận lệch DDL vs ép portable  

→ Lab: [18 — MySQL × PostgreSQL](../exercises/18-mysql-postgres-lab/brief.md)
