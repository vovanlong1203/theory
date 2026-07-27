# 05 — Networking

## 1. Port mapping

```bash
docker run -p 8080:80 nginx:alpine
# host:8080 → container:80
```

Trong container app listen `0.0.0.0:3000` — không chỉ `127.0.0.1` nếu muốn map ra ngoài.

---

## 2. Bridge network mặc định

Container cùng **user-defined network** gọi nhau bằng **tên container/service**.

```bash
docker network create appnet

docker run -d --name db --network appnet \
  -e POSTGRES_PASSWORD=postgres postgres:16-alpine

docker run -d --name api --network appnet \
  -p 3000:3000 -e DATABASE_URL=postgres://postgres:postgres@db:5432/postgres \
  myapi:1
```

Host name **`db`** resolve tới container Postgres — không dùng `localhost` từ trong `api` để trỏ DB (localhost = chính api).

---

## 3. `localhost` bẫy

| Từ đâu | `localhost` nghĩa |
|--------|-------------------|
| Trình duyệt trên máy bạn | Máy bạn |
| Trong container API | Chính container API |
| API → DB | Dùng tên service `db` |

---

## 4. Compose lo network giúp

Compose tạo network mặc định; service name = DNS name (ch.06–07).

---

## Checklist

- [ ] Giải thích `-p host:container`  
- [ ] API connect DB bằng hostname service  
- [ ] Không nhầm localhost  

→ [06 — Compose basics](../06-compose-basics/theory.md)
