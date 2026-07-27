# 04 — Volumes & bind mounts

Container filesystem mặc định **mất data** khi xóa container. DB cần **volume**.

---

## 1. Ba kiểu gắn dữ liệu

| Loại | Cú pháp ý | Dùng khi |
|------|-----------|----------|
| **Named volume** | `pgdata:/var/lib/postgresql/data` | Persist DB |
| **Bind mount** | `./src:/app/src` | Dev: sửa code host → thấy trong container |
| **tmpfs** | RAM | Ít dùng lúc đầu |

---

## 2. Named volume — Postgres

```bash
docker volume create pgdata

docker run --name pg -d \
  -e POSTGRES_PASSWORD=postgres \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16-alpine
```

`docker rm -f pg` rồi chạy lại cùng volume → **data còn**.

```bash
docker volume ls
docker volume inspect pgdata
```

---

## 3. Bind mount — dev

```bash
docker run --rm -it \
  -v "$(pwd)":/app \
  -w /app \
  node:22-alpine sh
```

Compose dev hay mount source + chạy `npm run dev`.

**Cẩn thận:** bind mount `node_modules` host/container lệch OS → hay dùng volume riêng cho `node_modules` hoặc cài trong container.

---

## 4. Quyền file

Linux: UID trong container ≠ host → permission denied.  
Dev Desktop Mac/Win ít đau hơn; production chú ý `chown`/user.

---

## Checklist

- [ ] Phân biệt volume vs bind mount  
- [ ] Postgres data sống sau khi xóa container  
- [ ] Biết rủi ro mount cả thư mục lẫn `.env`  

→ [05 — Networking](../05-networking/theory.md)
