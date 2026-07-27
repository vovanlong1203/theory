# Bài 01 — Sửa Compose YAML lỗi

File `compose.broken.yaml` (tự tạo với các lỗi):

1. Dùng Tab indent (hoặc lệch cột).  
2. `ports: 8080:80` thiếu list `-` / thiếu quote.  
3. `environment` viết sai kiểu.  

**Yêu cầu:** sửa thành `compose.yaml` chạy `nginx:alpine` port 8080, `docker compose -f compose.yaml config` không lỗi, `up -d` OK.

[`solution.md`](./solution.md)
