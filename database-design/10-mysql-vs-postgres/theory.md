# 10 — MySQL vs PostgreSQL: góc nhìn người thiết kế

Bạn không cần thuộc hết manual DBA. Bạn **phải** hiểu sâu những chỗ engine **thay đổi cách thiết kế schema**, constraint, index, và transaction.

> MySQL ở đây mặc định = **InnoDB** (engine production chuẩn).  
> PostgreSQL = Postgres “vanilla” (không kể fork đặc biệt).

---

## 1. Cùng là relational — khác triết lý

| | PostgreSQL | MySQL (InnoDB) |
|--|------------|----------------|
| Gốc | Object-relational, chuẩn SQL chặt | Nhanh, phổ biến web, “đủ dùng” historically |
| Constraint | Rất mạnh (CHECK, EXCLUDE, partial unique…) | Đủ dùng; một số tính năng đến muộn hơn |
| Extensibility | Extension (PostGIS, pg_trgm…) | Plugin/engine; ít “extension SQL” kiểu PG |
| JSON | JSONB mạnh + index GIN | JSON tốt dần (8.0+), vẫn khác mindset |
| Replication / ops | Logical + physical; ecosystem rộng | Rất quen thuộc trong LAMP / cloud managed |

**Thiết kế:** cùng một ERD logic có thể **không** map 1:1 sang DDL của 2 engine.

---

## 2. Checklist: thứ tự học để “thiết kế được”

1. Kiểu dữ liệu & NULL / collations  
2. PK / FK / UNIQUE / CHECK — engine enforce thế nào  
3. Index: B-Tree, covering, partial, fulltext  
4. Transaction + isolation + locking  
5. MVCC / undo — ảnh hưởng update lớn, vacuum vs purge  
6. Tính năng “thiết kế đẹp” chỉ có ở một bên (EXCLUDE, generated, JSON path…)  
7. Migration / online DDL thực tế  

Chương 11 = Postgres sâu · Chương 12 = MySQL sâu · Chương 13 = chọn engine khi design.

---

## 3. Bảng quyết định nhanh khi vẽ schema

| Nhu cầu thiết kế | Thường nghiêng |
|------------------|----------------|
| Constraint phức tạp, exclusion (booking overlap), partial unique soft-delete | **PostgreSQL** |
| Team quen MySQL, hosting/shared cũ, WordPress-era stack | **MySQL** |
| JSON document trong cột + query/index linh hoạt | **PostgreSQL (JSONB)** hoặc MySQL 8 JSON (cẩn thận) |
| Geo chuyên sâu | **PostgreSQL + PostGIS** |
| Read replica cực phổ biến, tooling quen | Cả hai đều OK trên managed cloud |
| Strict SQL / CTEs / window phức tạp lâu năm | Postgres historically mạnh hơn (MySQL 8 đã đuổi kịp nhiều) |

Không có “cái nào luôn hơn”. Có **cái nào khớp constraint nghiệp vụ bạn cần enforce trong DB**.

---

## 4. Ví dụ cùng nghiệp vụ — DDL lệch nhau

### Soft-delete + email unique chỉ khi active

**PostgreSQL — đẹp, enforce trong DB:**

```sql
CREATE UNIQUE INDEX ux_users_email_active
  ON users (email)
  WHERE deleted_at IS NULL;
```

**MySQL 8 — không có partial unique index kiểu PG.** Các hướng:

- Cột `email_active` generated / nullable trick  
- Unique trên `(email, deleted_at)` (yếu nếu nhiều soft-delete NULL)  
- Enforce ở app + job kiểm tra  

→ **Cùng design logic, khác khả năng bảo vệ ở DB.**

### Chống chồng lịch phòng

**PostgreSQL:** `EXCLUDE USING gist (room_id WITH =, daterange(...) WITH &&)`  
**MySQL:** không có exclusion constraint → bảng `booking_nights(room_id, stay_date)` PK, hoặc lock range trong app.

---

## 5. Isolation mặc định — ảnh hưởng design concurrency

| | Default isolation | Ý với design |
|--|-------------------|--------------|
| **PostgreSQL** | Read Committed | Cần `FOR UPDATE` / retry cho race kho |
| **MySQL InnoDB** | Repeatable Read | Gap lock / next-key lock — phantom khác PG; dễ “lock nhiều hơn tưởng” |

Thiết kế trừ kho / book slot phải viết **theo đúng engine**, không copy pseudo-code chung chung.

---

## 6. FK và index — bẫy phổ biến

| Hành vi | PostgreSQL | MySQL InnoDB |
|---------|------------|--------------|
| Tạo FK | **Không** tự tạo index cột FK | **Tự yêu cầu / tạo** index phía referencing |
| Xóa cha | Phải chọn ON DELETE rõ | Tương tự; cẩn thận với engine cũ/MyISAM (đừng dùng) |

Design review: luôn hỏi “cột FK đã có index cho join/filter chưa?” — với Postgres càng dễ quên.

---

## 7. Lộ trình đọc tiếp

1. [11 — PostgreSQL sâu cho thiết kế](../11-postgresql-deep/theory.md)  
2. [12 — MySQL (InnoDB) sâu cho thiết kế](../12-mysql-deep/theory.md)  
3. [13 — Chọn engine & design portable](../13-engine-design-choices/theory.md)  
4. Lab: [exercises/18-mysql-postgres-lab](../exercises/18-mysql-postgres-lab/brief.md)  

## Checklist chương 10

- [ ] Biết vì sao cùng ERD mà DDL 2 engine khác  
- [ ] Nêu 2 tính năng PG có mà MySQL khó bắt chước khi design  
- [ ] Nhớ default isolation 2 bên  
- [ ] Nhớ khác biệt index trên FK  
