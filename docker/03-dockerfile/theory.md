# 03 — Dockerfile

Dockerfile = công thức **build image** của bạn.

---

## 1. Chỉ thị cốt lõi

| Chỉ thị | Việc |
|---------|------|
| `FROM` | Image gốc |
| `WORKDIR` | Thư mục làm việc |
| `COPY` / `ADD` | Copy file (ưu tiên COPY) |
| `RUN` | Chạy lệnh lúc **build** |
| `ENV` | Biến môi trường |
| `EXPOSE` | Document port (không publish) |
| `CMD` | Lệnh mặc định lúc **run** |
| `ENTRYPOINT` | Entry cứng hơn (biết phân biệt) |

---

## 2. Ví dụ — static site (nginx)

```dockerfile
FROM nginx:1.27-alpine
COPY ./public /usr/share/nginx/html
EXPOSE 80
```

```bash
docker build -t mysite:1 .
docker run --rm -p 8080:80 mysite:1
```

---

## 3. Ví dụ — Node API đơn giản

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "server.js"]
```

**Thứ tự layer:** copy `package*.json` + `npm ci` **trước** copy source → cache dependency khi chỉ đổi code.

---

## 4. `.dockerignore`

Giống `.gitignore` — tránh copy `node_modules`, `.git`, `.env` vào image:

```gitignore
node_modules
.git
.env
.env.*
npm-debug.log
README.md
.next
dist
```

---

## 5. CMD vs RUN

- `RUN`: thực thi khi **build** (cài package).  
- `CMD`: khi **start container**.  

---

## 6. User không root (tốt dần)

```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```

Official image nhiều khi đã có user sẵn.

---

## Checklist

- [ ] Viết Dockerfile static + Node  
- [ ] Có `.dockerignore`  
- [ ] Hiểu cache `package.json` trước  

→ [04 — Volumes](../04-volumes/theory.md)
