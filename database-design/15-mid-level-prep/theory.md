# 15 — Lộ trình Mid-level (MySQL + PostgreSQL)

Mục tiêu: trả lời được vòng DB của **Backend Mid** khi JD ghi MySQL **hoặc** Postgres — bạn dùng được **cả hai** và nêu trade-off rõ.

---

## 1. Mid khác Junior thế nào?

| Junior thường | Mid được kỳ vọng |
|---------------|------------------|
| Vẽ được bảng + FK | Biện minh constraint, snapshot, soft-delete |
| Biết “có index” | Chọn composite/leftmost, covering, FK index |
| Biết ACID tên | Viết được trừ kho / booking / idempotency |
| Quen 1 engine | So sánh MySQL vs PG khi design lệch |
| “Thêm Redis” | Nêu stale, invalidation, khi nào đọc primary |
| Schema một lần | Expand/migrate/contract |

Công thức trả lời mid:

```text
Assumption (QPS/size) → Access pattern → Schema → Constraints
→ Indexes → Transaction/concurrency → Scale path → Trade-off engine
```

---

## 2. Must-know checklist (tick trước khi apply)

### Modeling
- [ ] Surrogate PK vs natural UNIQUE  
- [ ] 1-N / N-N / self-ref  
- [ ] 3NF + denormalize có chủ đích (snapshot, counter)  
- [ ] Soft delete + unique (cả 2 engine)  
- [ ] Multi-tenant `tenant_id` + unique theo tenant  

### Index
- [ ] Leftmost prefix  
- [ ] Partial index (PG) vs workaround MySQL  
- [ ] InnoDB clustered PK vs Postgres heap  
- [ ] FK index: MySQL vs PG  
- [ ] Đọc EXPLAIN ở mức “có scan/index không”  

### Concurrency
- [ ] Oversell SQL  
- [ ] Idempotency / webhook  
- [ ] Optimistic vs pessimistic  
- [ ] Deadlock + lock order  
- [ ] Default isolation: PG RC vs MySQL RR  

### Engine dual
- [ ] 7 khác biệt design (ch.10/14 Q20)  
- [ ] Booking: EXCLUDE vs booking_nights  
- [ ] JSONB+GIN vs JSON+generated  
- [ ] `TIMESTAMPTZ` vs `DATETIME` UTC  
- [ ] `ON CONFLICT` vs `ON DUPLICATE KEY`  

### Scale
- [ ] Cache-aside + rủi ro  
- [ ] Replica lag / read-your-writes  
- [ ] Outbox  
- [ ] Khi nào (chưa) shard  

---

## 3. Lịch ôn 14 ngày (mid dual-engine)

| Ngày | Việc | Output |
|------|------|--------|
| 1–2 | Ôn ch.01–06 + Interview cụm 1–3 | Tự giảng lại ACID + 3NF |
| 3–4 | Ch.10–13 engine | Bảng 7 khác biệt thuộc lòng |
| 5 | **Lab 18** phần A–B | DDL 2 file chạy được |
| 6 | Lab 18 phần C–D | Booking + stock 2 engine |
| 7 | Bài 01 MiniShop — DDL MySQL + Postgres | 2 file sql |
| 8 | Bài 02 Booking — 2 cách chống overlap | Trade-off viết 10 dòng |
| 9 | Bài 03 SaaS + 09 PayLite (chỉ logical + PG hoặc MySQL chọn 1) | Nêu chỗ cần ACID |
| 10 | Whiteboard: ecommerce + feed (giấy, 45p/đề) | Ghi trade-off |
| 11 | Whiteboard: chat + ride/booking | Ghi concurrency |
| 12 | Mock vòng 1 (schema) — xem script dưới | Tự ghi âm hoặc chat |
| 13 | Mock vòng 2 (index + concurrency + engine) | |
| 14 | Mock vòng 3 (system design DB) + ôn weak spots | |

---

## 4. Script mock phỏng vấn Mid (3 vòng)

Mỗi vòng ~45 phút. Trả lời nói to / viết markdown. Chấm bằng rubric cuối.

### Vòng 1 — Schema design (45p)

**Đề A (bắt buộc):** MiniShop checkout  
Yêu cầu interviewer (bạn tự hỏi):

1. Entities + quan hệ (5p)  
2. DDL engine bạn chọn trước (10p)  
3. Snapshot / soft delete / payment idempotency (10p)  
4. “Nếu đổi sang engine kia thì chỗ nào gãy?” (10p)  
5. Index top queries (10p)  

**Đề B (backup):** StayBook chống double-book — bắt buộc nêu **cả PG và MySQL**.

### Vòng 2 — Deep dive MySQL + Postgres (45p)

Hỏi lần lượt (2–3 phút/câu):

1. InnoDB clustered PK — UUID v4 làm PK được không?  
2. Postgres partial unique soft-delete — MySQL làm sao?  
3. Default isolation 2 bên — trừ kho viết thế nào?  
4. Composite `(tenant_id, created_at)` — query chỉ `created_at`?  
5. FK delete parent khi còn child — options?  
6. JSON field hay filter — index 2 engine?  
7. Gap lock MySQL là gì? Có khi nào gặp?  
8. `SELECT FOR UPDATE SKIP LOCKED` dùng case gì?  

### Vòng 3 — System design góc DB (45p)

Chọn 1:

- Food delivery status + driver GPS  
- SaaS subscription billing + webhook  
- Social home feed  

Bắt buộc cover: schema → hot path transaction → cache/replica → bottleneck tiếp theo → MySQL hay PG cho đề này.

---

## 5. Rubric chấm mid (/20 mỗi vòng)

| Tiêu chí | 0–1 | 2–3 | 4 |
|----------|-----|-----|---|
| Access pattern trước schema | Nhảy vào bảng | Có nêu query | Query → index → schema gắn khít |
| Constraints / integrity | Thiếu FK/unique | Đủ cơ bản | Snapshot + idempotency + edge |
| Concurrency | Không nhắc | Có lock/update | SQL cụ thể + retry/deadlock |
| Dual engine | Chỉ 1 engine | Nhắc khác biệt | Nêu chỗ DDL lệch + workaround |
| Scale | “Thêm Redis” | Có rủi ro stale | Có lộ trình đo rồi mới shard |
| Giao tiếp | Lan man | Khá rõ | Assumption + trade-off ngắn |

**Pass mid tạm:** ≥ 14/20 mỗi vòng, và **không fail** concurrency ở luồng tiền/kho.

---

## 6. Câu trả lời “đinh” mid dual-engine (thuộc ý)

### Soft-delete email unique

> Postgres: partial unique `WHERE deleted_at IS NULL`.  
> MySQL: generated column `IF(deleted_at IS NULL, email, NULL)` + UNIQUE (nhiều NULL được phép).

### Double-booking

> Postgres: `EXCLUDE` + `daterange`.  
> MySQL: `booking_nights(room_id, stay_date)` PK — insert đêm trùng = fail.

### Trừ kho

> `UPDATE … SET stock = stock - n WHERE id=? AND stock >= n` — giống cả hai; khác ở lock xung quanh (MySQL RR gap lock → giữ TX ngắn).

### Chọn engine trong interview

> “Em chọn Postgres nếu cần exclusion/partial unique/JSONB nặng; MySQL nếu team/client chuẩn InnoDB và PK tăng dần insert dày. Logical model giữ portable; DDL có thể lệch.”

---

## 7. Red flags tránh ở vòng mid

- Chỉ nói “em normalize hết” — không biết snapshot  
- “Index hết cột”  
- “Redis giữ stock”  
- Không phân biệt MySQL/PG khi hỏi soft-delete unique  
- Nhảy shard khi chưa nêu QPS/size  
- Transaction dài + gọi HTTP payment bên trong  

---

## 8. Nộp bài tự luyện (khuyến nghị)

Trong thư mục này tạo:

```
15-mid-level-prep/
  mocks/
    round1-minishop.md
    round2-engine.md
    round3-system.md
```

Sau mỗi mock: ghi điểm rubric + 3 chỗ yếu → ôn đúng chỗ (đừng đọc lại cả bộ).

---

## 9. Bắt đầu mock với AI / mentor

Nói: **“Mock vòng 1 Mid — MiniShop”**  
Trả lời như đang phỏng vấn (giả định + schema + SQL).  
Người hỏi chỉ hỏi follow-up, chấm cuối vòng.
