# Bài 06 — Compose API + Postgres

1. Dùng API bài 03 (hoặc mở rộng đọc `DATABASE_URL` và `/health` trả ok).  
2. `compose.yaml`: `db` (postgres + volume + healthcheck) + `api` (build ., ports 3000, env `DATABASE_URL=...@db:5432/...`, depends_on healthy).  
3. **Cấm** dùng `localhost` trong DATABASE_URL của api.  
4. `compose up --build` — chứng minh api reach db (log hoặc endpoint).  
5. `my-answer.md`: nếu đổi thành `@localhost` thì sao?

[`solution.md`](./solution.md)
