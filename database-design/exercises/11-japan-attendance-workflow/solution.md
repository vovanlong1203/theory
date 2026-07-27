# Đáp án gợi ý — KintaiFlow

## Schema trọng tâm

```sql
CREATE TABLE departments (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(20) NOT NULL UNIQUE,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
  id BIGSERIAL PRIMARY KEY,
  employee_code VARCHAR(30) NOT NULL UNIQUE,
  department_id BIGINT NOT NULL REFERENCES departments(id),
  manager_id BIGINT REFERENCES employees(id),
  full_name VARCHAR(150) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  hired_on DATE NOT NULL,
  deleted_at TIMESTAMPTZ
);

CREATE TABLE attendance_records (
  id BIGSERIAL PRIMARY KEY,
  employee_id BIGINT NOT NULL REFERENCES employees(id),
  work_date DATE NOT NULL,
  clock_in TIMESTAMPTZ,
  clock_out TIMESTAMPTZ,
  status VARCHAR(20) NOT NULL DEFAULT 'ok',
  UNIQUE (employee_id, work_date),
  CHECK (clock_out IS NULL OR clock_in IS NULL OR clock_out >= clock_in)
);
CREATE INDEX idx_attendance_dept_day ON attendance_records(work_date, employee_id);

CREATE TABLE requests (
  id BIGSERIAL PRIMARY KEY,
  employee_id BIGINT NOT NULL REFERENCES employees(id),
  type VARCHAR(30) NOT NULL CHECK (type IN ('paid_leave','sick_leave','overtime')),
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'draft','pending','approved','rejected','cancelled'
  )),
  start_at TIMESTAMPTZ NOT NULL,
  end_at TIMESTAMPTZ NOT NULL,
  ot_minutes INT, -- dùng cho overtime
  current_step SMALLINT NOT NULL DEFAULT 1,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (end_at > start_at)
);
CREATE INDEX idx_requests_employee ON requests(employee_id, start_at);

CREATE TABLE approval_steps (
  id BIGSERIAL PRIMARY KEY,
  request_id BIGINT NOT NULL REFERENCES requests(id) ON DELETE CASCADE,
  step_order SMALLINT NOT NULL,
  approver_id BIGINT NOT NULL REFERENCES employees(id),
  decision VARCHAR(20) NOT NULL DEFAULT 'pending'
    CHECK (decision IN ('pending','approved','rejected')),
  comment TEXT,
  decided_at TIMESTAMPTZ,
  UNIQUE (request_id, step_order)
);
CREATE INDEX idx_approvals_inbox ON approval_steps(approver_id, decision)
  WHERE decision = 'pending';

CREATE TABLE request_status_history (
  id BIGSERIAL PRIMARY KEY,
  request_id BIGINT NOT NULL REFERENCES requests(id),
  from_status VARCHAR(20),
  to_status VARCHAR(20) NOT NULL,
  changed_by BIGINT NOT NULL REFERENCES employees(id),
  changed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Chống chồng nghỉ phép (Postgres)

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE requests
ADD CONSTRAINT requests_leave_no_overlap
EXCLUDE USING gist (
  employee_id WITH =,
  tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (type IN ('paid_leave','sick_leave') AND status = 'approved');
```

## Luồng duyệt

1. Submit: `status=pending`, tạo 2 `approval_steps` (manager step 1, HR step 2).  
2. Inbox: `approval_steps` pending + `step_order = requests.current_step`.  
3. Approve step: cập nhật step; nếu còn bước → `current_step++`; hết bước → `requests.status=approved`.  
4. Reject bất kỳ bước → `rejected`.

## Điểm “kiểu Nhật”

- `employee_code` ổn định để đối soát ERP/payroll  
- History đầy đủ cho kiểm toán nội bộ  
- Không hard-delete employee có chứng từ  

## Index map

| Query | Index |
|-------|-------|
| Công tháng | `(employee_id, work_date)` — đã cover bởi UNIQUE |
| Inbox duyệt | partial `(approver_id) WHERE pending` |
| Chưa clock-in | employees ⨝ attendance theo `work_date` |
