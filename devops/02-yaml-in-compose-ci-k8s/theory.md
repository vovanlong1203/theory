# 02 — YAML trong Compose · Actions · Kubernetes

Cùng YAML, **schema khác nhau**. Đừng copy key Compose sang K8s.

---

## 1. Docker Compose

```yaml
services:
  api:
    build: ./api
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/app
    depends_on:
      - db
```

Đặc trưng: `services`, `volumes`, `ports: "host:container"`.

---

## 2. GitHub Actions

```yaml
name: CI
on:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
```

Đặc trưng: `on`, `jobs`, `runs-on`, `steps`, `uses` / `run`.

---

## 3. Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: ghcr.io/you/api:1.0.0
          ports:
            - containerPort: 3000
```

Đặc trưng: `apiVersion`, `kind`, `metadata`, `spec`.  
**Luôn** có `apiVersion` + `kind` + `metadata.name`.

---

## 4. So nhanh

| | Compose | Actions | K8s |
|--|---------|---------|-----|
| Mục tiêu | Chạy multi-container máy/VM | CI pipeline | Orchestrate cluster |
| Network DNS | tên service | runner | Service name |
| Scale | hạn chế | jobs matrix | replicas |

---

## 5. Multi-document YAML

```yaml
---
apiVersion: v1
kind: Service
...
---
apiVersion: apps/v1
kind: Deployment
...
```

`---` tách nhiều resource trong 1 file — hay gặp K8s.

---

## Checklist

- [ ] Nhận ra file đang là Compose / GHA / K8s  
- [ ] Không trộn key giữa các hệ  

→ [03 — CI/CD concepts](../03-cicd-concepts/theory.md)
