# 09 — Env, config & secrets mindset

## 1. 12-factor: config qua môi trường

```yaml
services:
  api:
    env_file:
      - .env
    environment:
      DATABASE_URL: ${DATABASE_URL}
```

`.env` (local, **không commit**):

```env
DATABASE_URL=postgres://postgres:postgres@db:5432/minishop
POSTGRES_PASSWORD=postgres
```

`.env.example` (commit được):

```env
DATABASE_URL=
POSTGRES_PASSWORD=
```

---

## 2. Không làm

- `ENV PASSWORD=secret` hardcode trong Dockerfile commit git  
- Copy `.env` vào image (`COPY . .` + quên dockerignore)  
- Log password  

---

## 3. Secrets thật (biết tên)

| Môi trường | Hướng |
|------------|--------|
| Local | `.env` gitignored |
| CI | GitHub Actions secrets |
| Prod | Cloud secret manager / Compose secrets / K8s secrets |

Compose `secrets:` — biết có; mid local dùng `.env` cẩn thận là đủ bắt đầu.

---

## 4. Build-arg vs runtime env

- `ARG` / `--build-arg`: lúc **build** (public URL…).  
- `ENV` / compose `environment`: lúc **chạy**.  

Secret DB → runtime, không bake vào image layer.

---

## Checklist

- [ ] `.env` + `.env.example` + dockerignore `.env`  
- [ ] Phân biệt build-arg vs runtime  
- [ ] Không commit secret  

→ [10 — Dev vs prod](../10-dev-prod-patterns/theory.md)
