# Bài 10 — Capstone (Dự án tổng hợp)

> Chọn **1 đề** và thiết kế end-to-end như bạn đang làm technical design doc cho team.

**Độ khó:** ★★★★  
**Thời gian:** 4–8 giờ (chia 2–3 buổi)  
**Lý thuyết:** Tất cả chương  

---

## Cách làm

1. Chọn **một** đề bên dưới (hoặc đề thật bạn đang/muốn làm — ghi rõ).  
2. Viết tài liệu theo mục “Deliverables”.  
3. Không cần implement app — nhưng schema phải đủ để engineer khác code theo được.  
4. Sau khi xong, tự review bằng checklist cuối bài trước khi mở gợi ý chấm điểm.

---

## Đề A — “Chợ phiên” Marketplace C2C

Giống Chợ Tốt / Facebook Marketplace:

- User đăng listing (ảnh, giá, danh mục, địa điểm)
- Chat trong listing giữa buyer–seller
- Đánh dấu sold; report spam
- Search theo category + city + khoảng giá

**Điểm nhấn DB:** listing lifecycle, chat gắn listing, chống spam report, search indexes.

---

## Đề B — “ClinicBook” Đặt lịch phòng khám

- Bác sĩ, chuyên khoa, lịch làm việc theo slot
- Bệnh nhân đặt slot; không double-book
- Hồ sơ khám (medical note) bảo mật — ai được đọc?
- Nhắc lịch (outbox → notification)

**Điểm nhấn DB:** slot locking, PII/medical data tách bảng, outbox.

---

## Đề C — “SubBill” SaaS subscription + usage billing

- Tenant subscribe plan (monthly/yearly)
- Metered usage (API calls) cộng dồn theo tháng
- Invoice + payment + dunning (retry fail)
- Feature gate theo plan

**Điểm nhấn DB:** subscription state machine, usage aggregation, idempotent billing webhook.

---

## Đề D — Đề án của bạn

Viết 8–12 bullets requirements như các brief trước, rồi thiết kế. Phải có ít nhất:

- 1 luồng tiền **hoặc** inventory **hoặc** scheduling  
- 1 chỗ concurrency  
- 1 chỗ denormalize có chủ đích  

---

## Deliverables (bắt buộc)

Tạo file `my-capstone.md` trong thư mục này với:

1. **Problem & scope** (in / out)  
2. **Actors & user stories** (8+ stories)  
3. **ERD** (mermaid)  
4. **Full SQL schema** (constraints đầy đủ)  
5. **Top 10 queries → indexes**  
6. **Critical transactions** (sequence)  
7. **Consistency map**: chỗ strong / eventual  
8. **Polyglot**: Postgres + (Redis/search/queue) nếu cần — vai trò từng thứ  
9. **Migration & soft launch**: giả sử có data cũ  
10. **Risks & mitigations**  

## Checklist tự review trước khi nộp (tự chấm)

- [ ] Mọi bảng có PK rõ  
- [ ] FK/UNIQUE phản ánh luật nghiệp vụ  
- [ ] Chứng từ có snapshot khi cần  
- [ ] Tiền/kho/slot có chống race  
- [ ] Idempotency cho webhook/pay  
- [ ] Index khớp page thật của UI  
- [ ] Có nêu gì *không* làm trong v1  
- [ ] Trade-off viết được 5 câu “vì sao không chọn cách kia”

## Gợi ý chấm điểm / hướng đạt điểm cao

[`solution.md`](./solution.md) — không phải đáp án một schema, mà rubric + mẫu outline đề B.
