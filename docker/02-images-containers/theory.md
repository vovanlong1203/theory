# 02 — Images & containers (lệnh sống còn)

## 1. Image

Image = filesystem + metadata + lệnh mặc định (layers chỉ đọc).  
Tên: `nginx:1.27`, `postgres:16`, `node:22-alpine`.

```bash
docker pull nginx:1.27-alpine
docker images
# hoặc: docker image ls
```

---

## 2. Container lifecycle

```bash
docker run --name web -d -p 8080:80 nginx:1.27-alpine
# -d detached  -p host:container  --name đặt tên

docker ps              # đang chạy
docker ps -a           # cả đã dừng
docker logs web
docker logs -f web     # follow

docker exec -it web sh # vào shell (alpine dùng sh)
docker stop web
docker start web
docker rm web          # xóa container đã stop
docker rm -f web       # force
```

Mở浏览器: `http://localhost:8080`.

---

## 3. `run` flags hay dùng

| Flag | Ý |
|------|---|
| `-d` | Chạy nền |
| `-p 3000:3000` | Map port |
| `--name` | Tên cố định |
| `-e KEY=val` | Env |
| `-v vol:/path` | Volume (ch.04) |
| `--rm` | Xóa khi stop |
| `-it` | Interactive TTY |

---

## 4. Dọn rác

```bash
docker container prune
docker image prune
docker system df
```

Cẩn thận `docker system prune -a` — xóa nhiều.

---

## 5. Ví dụ Postgres nhanh

```bash
docker run --name pg -d \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=minishop \
  -p 5432:5432 \
  postgres:16-alpine

docker exec -it pg psql -U postgres -d minishop
```

---

## Checklist

- [ ] `run` / `ps` / `logs` / `exec` / `stop` / `rm`  
- [ ] Hiểu `-p 8080:80`  
- [ ] Chạy được nginx + postgres thử  

→ [03 — Dockerfile](../03-dockerfile/theory.md)
