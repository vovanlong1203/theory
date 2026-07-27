# Gợi ý capstone — checklist đối chiếu

## Cây file

```text
compose.yaml
compose.dev.yaml      # optional
.env.example
.gitignore            # .env
api/Dockerfile        # multi-stage
api/...
init.sql
README-capstone.md
```

## compose.yaml (mẫu)

```yaml
services:
  db:
    image: postgres:16-alpine
    env_file: .env
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d minishop"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine

  api:
    build:
      context: ./api
      target: runner
    env_file: .env
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started

volumes:
  pgdata:
```

## 5 câu tự kiểm

1. API dùng `@db` không `@localhost`  
2. `down -v` xóa data — biết rủi  
3. Không commit `.env`  
4. package.json copy trước để cache  
5. Dev mới bind mount; prod copy vào image  
