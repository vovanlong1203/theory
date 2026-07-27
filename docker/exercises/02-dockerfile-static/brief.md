# Bài 02 — Dockerfile static

1. Tạo `public/index.html` chữ “MiniShop”.  
2. Dockerfile: `FROM nginx:alpine`, copy `public` vào html dir.  
3. `.dockerignore` bỏ `.git`.  
4. `docker build -t mysite:1 .` rồi run `-p 8080:80`.  
5. Browser thấy MiniShop.

[`solution.md`](./solution.md)
