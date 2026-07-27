# 06 — Docker Compose basics

Compose = khai báo **nhiều container** trong 1 file YAML, một lệnh lên/xuống.

---

## 1. File

Tên hiện đại: `compose.yaml` (hoặc `docker-compose.yml`).

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./public:/usr/share/nginx/html:ro
```

```bash
docker compose up -d
docker compose ps
docker compose logs -f web
docker compose down        # dừng + xóa container (volume named giữ nếu không -v)
```

---

## 2. Build từ Dockerfile

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
```

```bash
docker compose up -d --build
```

---

## 3. Lệnh hay dùng

| Lệnh | Việc |
|------|------|
| `up -d` | Tạo & chạy nền |
| `down` | Dừng & xóa container/network |
| `down -v` | Cả volume — **mất data DB** |
| `logs -f` | Xem log |
| `exec service sh` | Vào shell |
| `restart service` | Restart |

---

## 4. Project name

Thư mục hiện tại = project name (prefix container).  
Đổi: `docker compose -p minishop up -d`.

---

## Checklist

- [ ] Viết `compose.yaml` 1 service  
- [ ] `up` / `down` / `logs`  
- [ ] Phân biệt `down` vs `down -v`  

→ [07 — Compose multi-service](../07-compose-multi-service/theory.md)
