# Bài 03 — TaskFlow (SaaS B2B multi-tenant)

> Gần Jira / Asana / Linear thu nhỏ: nhiều công ty (tenant) trên một app, dữ liệu phải tách biệt.

**Độ khó:** ★★☆  
**Thời gian:** 90 phút  
**Lý thuyết:** 02, 05, 08, 09  

---

## Bối cảnh

Bạn xây SaaS quản lý task. Mỗi khách hàng trả phí = 1 **workspace/tenant**. Lỗi lẫn data giữa tenant = thảm họa production.

## Functional requirements

1. `tenants` (workspaces): name, slug unique, plan (`free`/`pro`).
2. User có thể thuộc nhiều tenant (nhân viên agency). Bảng membership + role: `owner` | `admin` | `member`.
3. Trong tenant:
   - `projects`
   - `tasks` thuộc project: title, description, status (`todo`/`doing`/`done`), priority, assignee (user trong tenant), due_date.
   - Task có nhiều `labels` (N:N).
   - `comments` trên task.
4. Mọi bảng nghiệp vụ phải có chiến lược **cô lập tenant** (thường `tenant_id`).
5. Invite: `invitations` email + token + role, hết hạn.
6. Audit: ai đổi status task (bảng history hoặc audit_logs).

## Queries thật trong app

1. List projects của tenant hiện tại.
2. Board: tasks của project group theo status (filter assignee).
3. “My tasks” across projects trong 1 tenant (assignee = me, status != done).
4. Search task title trong tenant (ILIKE / later full-text).

## Ràng buộc bảo mật dữ liệu

- Không được thiết kế sao cho quên `tenant_id` là “vẫn query được hết”.
- Index phải **bắt đầu bằng `tenant_id`** khi filter theo tenant.

## Câu hỏi bắt buộc trả lời trong bài

1. Chọn mô hình: `tenant_id` shared DB vs schema-per-tenant vs DB-per-tenant — vì sao cho MVP?
2. UNIQUE `slug` của project: unique global hay unique trong tenant?
3. User email unique global thế nào khi multi-tenant?

## Deliverables

Template đầy đủ + nêu rõ composite unique / index cho tenant.

## Đáp án

[`solution.md`](./solution.md)
