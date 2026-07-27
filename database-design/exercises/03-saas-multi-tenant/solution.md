# Đáp án gợi ý — TaskFlow SaaS

## Multi-tenancy cho MVP

**Shared DB + cột `tenant_id`**: đơn giản vận hành, đủ cho giai nghìn tenant nhỏ.  
Schema/DB-per-tenant để sau khi có enterprise isolation / compliance.

## Schema trọng tâm

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,  -- identity global
  name VARCHAR(150) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenants (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  slug VARCHAR(80) NOT NULL UNIQUE,    -- URL: app.com/t/{slug}
  plan VARCHAR(20) NOT NULL CHECK (plan IN ('free','pro')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  role VARCHAR(20) NOT NULL CHECK (role IN ('owner','admin','member')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, user_id)
);
CREATE INDEX idx_memberships_user ON memberships(user_id);

CREATE TABLE projects (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  name VARCHAR(200) NOT NULL,
  slug VARCHAR(80) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, slug)  -- không unique global
);
CREATE INDEX idx_projects_tenant ON projects(tenant_id);

CREATE TABLE tasks (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id), -- denormalize để RLS/filter nhanh
  project_id BIGINT NOT NULL REFERENCES projects(id),
  title VARCHAR(300) NOT NULL,
  description TEXT,
  status VARCHAR(20) NOT NULL CHECK (status IN ('todo','doing','done')),
  priority SMALLINT NOT NULL DEFAULT 0,
  assignee_id BIGINT REFERENCES users(id),
  due_date DATE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_tasks_project_status ON tasks(tenant_id, project_id, status);
CREATE INDEX idx_tasks_my ON tasks(tenant_id, assignee_id, status)
  WHERE status <> 'done';

CREATE TABLE labels (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  name VARCHAR(50) NOT NULL,
  color VARCHAR(20),
  UNIQUE (tenant_id, name)
);

CREATE TABLE task_labels (
  task_id BIGINT NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
  label_id BIGINT NOT NULL REFERENCES labels(id) ON DELETE CASCADE,
  PRIMARY KEY (task_id, label_id)
);

CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  task_id BIGINT NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
  author_id BIGINT NOT NULL REFERENCES users(id),
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_comments_task ON comments(tenant_id, task_id, created_at);

CREATE TABLE invitations (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  email VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL,
  token VARCHAR(64) NOT NULL UNIQUE,
  expires_at TIMESTAMPTZ NOT NULL,
  accepted_at TIMESTAMPTZ
);

CREATE TABLE task_status_history (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL,
  task_id BIGINT NOT NULL REFERENCES tasks(id),
  from_status VARCHAR(20),
  to_status VARCHAR(20) NOT NULL,
  changed_by BIGINT NOT NULL REFERENCES users(id),
  changed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Điểm production

- App middleware: set `current_tenant_id` từ URL/subdomain; **mọi query** có `WHERE tenant_id = ?`.
- Postgres RLS (row level security) là lớp bổ sung tốt — optional nâng cao.
- `tasks.tenant_id` trùng với `projects.tenant_id`: denormalize có chủ đích để không join khi authorize.

## Trả lời câu hỏi brief

1. Shared + `tenant_id` cho MVP.  
2. `UNIQUE (tenant_id, slug)`.  
3. `users.email` unique global; quyền theo `memberships`.
