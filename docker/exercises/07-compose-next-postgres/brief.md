# Bài 07 — Next (hoặc Node) + Postgres + .env

1. App Next tối giản **hoặc** Node: trang/API đọc số row từ bảng `products` (tạo migration SQL init).  
2. Compose: `db` + `web`/`api`.  
3. `.env` + `.env.example`; `.dockerignore` / `.gitignore` chặn `.env`.  
4. Optional: mount `docker/init.sql` vào `/docker-entrypoint-initdb.d`.  
5. Document lệnh `up` và URL mở.

Gợi ý init:

```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  price INT NOT NULL
);
INSERT INTO products(name, price) VALUES ('Áo', 199000);
```

[`solution.md`](./solution.md)
