# 10 — Dev vs production patterns

## 1. Hai mục tiêu khác nhau

| | Dev | Prod |
|--|-----|------|
| Mục tiêu | Feedback nhanh | Ổn định, nhỏ, an toàn |
| Code | Bind mount + hot reload | Copy vào image |
| Command | `npm run dev` | `node server.js` / standalone |
| Dependencies | Có devDependencies | Chỉ production |
| Secrets | `.env` local | Secret manager |

---

## 2. Compose override

```text
compose.yaml           # chung
compose.dev.yaml       # mount + dev command
compose.prod.yaml      # rebuild, restart policy
```

```bash
docker compose -f compose.yaml -f compose.dev.yaml up
```

---

## 3. Ví dụ dev API

```yaml
# compose.dev.yaml
services:
  api:
    build:
      context: ./api
      target: dev   # stage Dockerfile có nodemon
    volumes:
      - ./api:/app
      - /app/node_modules
    command: npm run dev
```

Volume ẩn `/app/node_modules` tránh đè bằng folder host trống.

---

## 4. Restart policy (prod-ish)

```yaml
services:
  api:
    restart: unless-stopped
```

---

## 5. Một Dockerfile nhiều stage target

```dockerfile
FROM node:22-alpine AS deps
...
FROM deps AS dev
CMD ["npm", "run", "dev"]

FROM deps AS build
RUN npm run build

FROM node:22-alpine AS prod
COPY --from=build ...
CMD ["node", "dist/index.js"]
```

`docker build --target prod`.

---

## Checklist

- [ ] Không dùng image `dev` lên prod  
- [ ] Biết compose merge file  
- [ ] Hot reload = bind mount, không phải bake code  

→ [11 — Troubleshooting](../11-troubleshooting/theory.md)
