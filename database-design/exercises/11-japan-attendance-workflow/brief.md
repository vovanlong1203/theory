# Bài 11 — KintaiFlow (勤怠 + ワークフロー) · Hướng Nhật

> Hệ thống chấm công + đơn xin nghỉ/OT với chuỗi phê duyệt — rất phổ biến ở dự án 業務システム cho client Nhật.

**Track:** 🇯🇵 Nhật  
**Độ khó:** ★★☆  
**Thời gian:** 90–120 phút  
**Liên quan:** 03, 06, 08  

---

## Bối cảnh

Công ty Nhật ~500 nhân sự. Nhân viên chấm công; quản lý duyệt đơn. Bạn thiết kế DB cho module HR nội bộ (1 công ty, chưa cần multi-tenant SaaS).

## Actors

- Employee
- Manager (trưởng đơn vị)
- HR admin

## Functional requirements

1. `employees`: mã nhân viên unique (`employee_code`), thuộc `departments`, có `manager_id` (self-ref).
2. Chấm công theo ngày: `attendance_records` — `work_date`, `clock_in`, `clock_out`, `status` (`ok` / `missing` / `late`…). Một employee **một record / ngày**.
3. Đơn từ (`requests`):
   - Loại: `paid_leave` | `sick_leave` | `overtime`
   - Khoảng thời gian / số giờ OT
   - Status: `draft` → `pending` → `approved` | `rejected` | `cancelled`
4. **Chuỗi duyệt** (`approvals`): có thể 2 bước (manager → HR) tùy loại đơn. Mỗi bước: approver, decision, comment, `decided_at`.
5. Không cho 2 đơn `paid_leave` **approved** chồng ngày của cùng employee.
6. Audit: ai đổi status đơn (history).
7. PII nhẹ: lưu email/phone; ghi chú chỗ nào cần hạn chế log.

## Queries thật

1. Bảng công tháng của 1 employee.
2. Inbox duyệt: đơn `pending` mà user hiện tại là approver bước hiện tại.
3. Phòng ban: ai chưa clock-in hôm nay.
4. Tổng giờ OT approved trong tháng theo employee.

## Bắt buộc nêu trong bài

- Model “bước duyệt hiện tại” thế nào (cột trên request vs bảng approvals).
- Chống chồng nghỉ phép (constraint / exclusion / app check).
- Vì sao attendance dùng UNIQUE `(employee_id, work_date)`.

## Deliverables

Theo [`../_template.md`](../_template.md).

## Đáp án

[`solution.md`](./solution.md)
