# Bài 18 — Lab MySQL × PostgreSQL (bắt buộc nếu muốn thiết kế thật)

> Không chỉ học lý thuyết engine — bạn phải **viết DDL 2 phía** và thấy rule nào gãy.

**Độ khó:** ★★★  
**Thời gian:** 3–4 giờ (chia buổi)  
**Đọc trước:** [10](../../10-mysql-vs-postgres/theory.md) · [11](../../11-postgresql-deep/theory.md) · [12](../../12-mysql-deep/theory.md) · [13](../../13-engine-design-choices/theory.md)

---

## Chuẩn bị môi trường (gợi ý)

```bash
# ví dụ docker — tùy máy bạn
docker run -d --name pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16
docker run -d --name my -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 mysql:8.4
```

Tạo file:

```
18-mysql-postgres-lab/
  my-answer.md
  ddl/postgres.sql
  ddl/mysql.sql
```

---

## Phần A — Kiểu dữ liệu & thời gian (45 phút)

Thiết kế bảng `events`:

- id  
- title  
- amount (tiền VND)  
- occurred_at (thời điểm tuyệt đối)  
- metadata (JSON: `{"source":"ios","campaign":"..."}`)  
- created_at  

**Yêu cầu:**

1. DDL Postgres + DDL MySQL.  
2. Giải thích chọn `NUMERIC` vs `BIGINT` cents; `TIMESTAMPTZ` vs `DATETIME`.  
3. Index để filter `metadata.source` = `ios` ở **cả hai** engine (cách có thể khác nhau).

---

## Phần B — Soft-delete + unique email (45 phút)

Bảng `users`: email unique **chỉ khi chưa xóa mềm**.

1. DDL Postgres dùng **partial unique index**.  
2. DDL MySQL dùng **generated column** (hoặc cách bạn biện minh).  
3. Test case (mô tả hoặc chạy SQL):  
   - 2 user active cùng email → fail  
   - 1 deleted + 1 active cùng email → OK  
   - 2 deleted cùng email → OK  

---

## Phần C — Chống double-booking (60–90 phút)

`rooms` + `bookings(room_id, check_in, check_out, status)`.

Luật: không 2 booking `confirmed` chồng ngày trên cùng room.  
`daterange` chuẩn khách sạn: gồm check_in, **không** gồm check_out.

1. **Postgres:** `EXCLUDE` + `btree_gist`.  
2. **MySQL:** mô hình `booking_nights(room_id, stay_date, booking_id)` PK hoặc cách khác **enforce trong DB**.  
3. Pseudo-transaction tạo booking 2 phía.  
4. Trả lời: portable 100% được không? team 5 người nên chọn engine nào cho product booking?

---

## Phần D — Trừ kho + isolation (45 phút)

`products(id, stock)`. Hai concurrent checkout mua món cuối.

1. Viết statement an toàn cho Postgres (Read Committed).  
2. Viết tương đương MySQL InnoDB (Repeatable Read).  
3. Nêu khác biệt lock bạn cần lưu ý (gap lock / `FOR UPDATE`).  
4. (Bonus) `SELECT … FOR UPDATE SKIP LOCKED` use case hàng đợi — có ở cả hai không?

---

## Phần E — Design doc ngắn (20 phút)

Chọn **một** engine cho sản phẩm “StayBook + MiniShop” của bạn và viết:

- Why this engine  
- 3 features bạn dựa vào  
- 3 rủi ro / thứ phải xử lý ở app  

---

## Deliverables

`my-answer.md` + `ddl/postgres.sql` + `ddl/mysql.sql`.

Tự chấm / 10 theo [`../README.md`](../README.md); thêm điểm: “có chạy thử hoặc mô tả kết quả test phần B/C”.

## Đáp án gợi ý

[`solution.md`](./solution.md)
