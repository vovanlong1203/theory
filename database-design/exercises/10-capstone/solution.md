# Capstone — Rubric & mẫu outline (Đề B ClinicBook)

> Capstone không có một schema “đúng duy nhất”. File này giúp bạn tự chấm và xem một outline đạt điểm cao.

## Rubric / 20

| Hạng mục | Điểm | Dấu hiệu đạt |
|----------|------|----------------|
| Scope & stories rõ | 0–2 | In/out boundary; stories đo được |
| ERD đủ entity | 0–3 | Không thiếu actor/chứng từ chính |
| Constraints chặt | 0–3 | UNIQUE/CHECK/FK đúng luật |
| Concurrency đúng chỗ | 0–3 | Slot/tiền/kho có lock/constraint |
| Indexes theo query | 0–3 | Mỗi UI list có index biện minh |
| Patterns (soft delete, outbox, snapshot, idempotency) | 0–3 | Dùng đúng chỗ, không copy cho vui |
| Scale & polyglot | 0–2 | Redis/queue/search có vai trò rõ |
| Trade-offs & risks | 0–1 | Có phương án thay thế bị loại |

**≥ 16 / 20:** sẵn sàng đem đi thảo luận với mentor/team.

---

## Mẫu outline đạt điểm — Đề B ClinicBook

### Scope

**In:** đặt slot, hồ sơ khám cơ bản, nhắc lịch.  
**Out:** bảo hiểm phức tạp, telehealth video, kê đơn liên thông quốc gia.

### Entities chính

`patients`, `doctors`, `specialties`, `doctor_schedules`, `slots`, `appointments`, `medical_notes`, `outbox_events`, `users` (auth).

### Chống double-book

```text
slots(id, doctor_id, starts_at, ends_at, status free|held|booked)
UNIQUE(doctor_id, starts_at)
appointments(slot_id UNIQUE, patient_id, status, …)

Booking:
BEGIN
  UPDATE slots SET status='booked' WHERE id=? AND status='free'  -- 0 row = thua
  INSERT appointments …
  INSERT outbox reminder
COMMIT
```

Hoặc `EXCLUDE` overlap trên appointments theo doctor + time range (giống bài StayBook).

### Medical notes

- Bảng tách `medical_notes(appointment_id, author_doctor_id, body_encrypted_or_text, visibility)`
- Không nhồi vào `users`
- Audit ai đọc (optional `note_access_logs`) — nêu nếu làm healthcare thật

### Outbox

Nhắc lịch 24h trước: worker đọc `outbox` → push notification.

### Indexes

- `slots(doctor_id, starts_at) WHERE status='free'`
- `appointments(patient_id, starts_at DESC)`
- `appointments(doctor_id, starts_at)`

### Consistency

| Luồng | Mức |
|-------|-----|
| Book slot | Strong, 1 transaction |
| Gửi email nhắc | Eventual via outbox |
| Search bác sĩ theo chuyên khoa | Read model đơn giản / cache TTL ngắn |

### Risks

| Risk | Mitigation |
|------|------------|
| Bác sĩ hủy lịch hàng loạt | Status + notify outbox; không xóa cứng appointment |
| PII leak | Tách bảng, quyền app theo role, không log body note |
| No-show | Status + policy hold slot |

---

## Sau capstone

Bạn đã đi hết vòng: lý thuyết → bài domain → design doc.  
Bước tiếp theo thực chiến: chọn 1 đề, **implement schema bằng migration Postgres thật** + viết 5 test concurrency (race trừ kho / book slot / transfer).
