# 05 — CI: build Docker image & push registry

Nối với curriculum `docker/`: CI **build Dockerfile** → đẩy **GHCR / Docker Hub**.

---

## 1. Flow

```text
test pass → docker build → docker push ghcr.io/org/app:<sha>
```

---

## 2. Ví dụ GitHub Actions + GHCR

```yaml
name: Build image

on:
  push:
    branches: [main]

env:
  IMAGE: ghcr.io/${{ github.repository_owner }}/minishop-api

jobs:
  docker:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/build-push-action@v6
        with:
          context: ./api
          push: true
          tags: |
            ${{ env.IMAGE }}:${{ github.sha }}
            ${{ env.IMAGE }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Prod nên deploy bằng tag **sha**, không chỉ `latest`.

---

## 3. Build-arg / secret lúc build

- Không truyền password DB vào `docker build` layer.  
- Runtime secret lúc deploy K8s/Compose.

---

## 4. CI với service Postgres (test integration)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    env:
      POSTGRES_PASSWORD: postgres
    ports:
      - 5432:5432
    options: >-
      --health-cmd "pg_isready"
      --health-interval 5s
```

`DATABASE_URL=postgres://postgres:postgres@localhost:5432/postgres` trên runner.

---

## Checklist

- [ ] Workflow build-push được (ít nhất hiểu từng step)  
- [ ] Tag bằng sha  
- [ ] Biết GITHUB_TOKEN push GHCR  

→ [06 — K8s fundamentals](../06-k8s-fundamentals/theory.md)
