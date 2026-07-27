# Bài 05 — Compose nginx + bind

1. `public/index.html` nội dung tùy ý.  
2. `compose.yaml`: service `web` image nginx, ports 8080:80, volume `./public:/usr/share/nginx/html:ro`.  
3. `docker compose up -d` — sửa HTML trên host, refresh thấy đổi (có thể cần hard refresh).  
4. `docker compose down`.

[`solution.md`](./solution.md)
