# 08 — Multi-stage build & tối ưu image

## 1. Vấn đề

Image build có compiler, `node_modules` dev, cache → **phình to**, nhiều CVE surface.

**Multi-stage:** stage build → copy artifact sang stage runtime mỏng.

---

## 2. Ví dụ Node API

```dockerfile
# ---- build ----
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# ---- run ----
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

---

## 3. Next.js (ý)

Next có `output: 'standalone'` trong `next.config` → copy `.next/standalone` vào image nhỏ.  
Đọc docs Next “Docker” thời điểm bạn dùng — pattern chuẩn Vercel docs.

---

## 4. Layer cache tips

1. File ít đổi trước (`package-lock.json`)  
2. `.dockerignore` bỏ rác  
3. Pin tag image (`node:22-alpine` không phải `node:latest` mơ hồ trên prod)  
4. Ít `RUN` gộp khi hợp lý: `RUN apk add --no-cache ...`

---

## 5. Alpine vs distrolite

Alpine nhỏ, đôi khi khác libc (`musl`). Một số native module khó — lúc đó `node:22-slim` (Debian).

---

## Checklist

- [ ] Viết được multi-stage 2 giai  
- [ ] Không copy cả máy build vào runtime  
- [ ] Pin version base image  

→ [09 — Env & config](../09-env-config/theory.md)
