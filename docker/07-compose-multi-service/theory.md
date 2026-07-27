# 07 — Compose multi-service (web + DB + Redis)

## 1. Stack điển hình MiniShop

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: minishop
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"   # optional: chỉ mở khi cần tool host
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d minishop"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  api:
    build: ./api
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/minishop
      REDIS_URL: redis://redis:6379
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

Hostname trong network Compose: `db`, `redis`, `api`.

---

## 2. `depends_on` + healthcheck

`depends_on` không chờ DB “ready nhận query” trừ khi dùng **condition: service_healthy**.  
App vẫn nên **retry connect** lúc boot.

---

## 3. MySQL tương đương

```yaml
db:
  image: mysql:8.4
  environment:
    MYSQL_ROOT_PASSWORD: root
    MYSQL_DATABASE: minishop
  volumes:
    - mysqldata:/var/lib/mysql
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-proot"]
    interval: 5s
    retries: 10
```

`DATABASE_URL` host = `db`.

---

## 4. Profiles (optional)

```yaml
services:
  mailhog:
    image: mailhog/mailhog
    profiles: ["dev"]
```

`docker compose --profile dev up -d` — không lên prod.

---

## Checklist

- [ ] Compose web+db chạy, API nối bằng `@db`  
- [ ] Volume giữ data  
- [ ] Healthcheck DB  

→ [08 — Multi-stage](../08-multistage-optimize/theory.md)
