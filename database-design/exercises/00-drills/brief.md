# Drills ngắn — khởi động trước dự án lớn

Mỗi drill 15–25 phút. Làm trên giấy / `my-answer.md`. Không cần full template dài — chỉ: **bảng + constraint + 1 transaction nếu có**.

---

## Drill 1 — Unique đúng nghĩa

App “mã giảm giá”: mỗi `code` unique khi đang active; code hết hạn/hủy được tạo lại cùng tên.

**Hãy:** thiết kế UNIQUE sao cho hợp soft-deactivate.

---

## Drill 2 — N:N có thuộc tính

User ↔ Course nhưng cần `enrolled_at`, `progress_pct`, `certificate_url`.

**Hãy:** vẽ junction; PK chọn gì?

---

## Drill 3 — Snapshot vs live

Order line có `product_id`. Sếp hỏi: “Đơn tháng trước hiện giá mới của SP — đúng hay sai?”

**Hãy:** trả lời + sửa schema nếu sai.

---

## Drill 4 — Index sai thứ tự

Có index `(shop_id, created_at)`. Query: `WHERE created_at > now() - interval '1 day'`.

**Hãy:** index có giúp không? Sửa thế nào nếu báo cáo cross-shop theo ngày là chính?

---

## Drill 5 — Lost update

`posts.like_count` và bảng `likes`. Hai request like cùng lúc.

**Hãy:** pseudo-transaction an toàn + chặn like 2 lần.

---

## Drill 6 — Polymorphic

`attachments` gắn được `tasks` hoặc `comments`.

**Hãy:** nêu 2 cách schema + chọn 1 cho team 5 người (ưu tiên integrity).

---

## Drill 7 — Soft delete + FK

`products` soft delete; `order_items` vẫn trỏ product đã xóa.

**Hãy:** ON DELETE behavior? Query catalog mặc định?

---

## Drill 8 — Idempotency

Webhook Stripe gửi 3 lần cùng `event_id`.

**Hãy:** bảng + luồng xử lý không cộng tiền 3 lần.

---

## Drill 9 — Multi-tenant footgun

Junior viết: `SELECT * FROM tasks WHERE id = 5` (quên tenant).

**Hãy:** biện pháp schema/app giảm blast radius.

---

## Drill 10 — Chọn DB

Feed notification 1M user, mỗi user 500 noti, đọc page mới nhất.

**Hãy:** Postgres only vs Postgres+Redis vs Cassandra-ish — chọn 1 và vì sao.

---

## Đáp án ngắn

[`solution.md`](./solution.md)
