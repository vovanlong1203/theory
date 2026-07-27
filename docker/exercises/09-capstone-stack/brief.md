# Bài 09 — Capstone Compose stack

**Thời gian:** nửa ngày · Ghép kiến thức

## Yêu cầu tối thiểu

`compose.yaml` (+ optional `compose.dev.yaml`):

| Service | Vai trò |
|---------|---------|
| `db` | Postgres hoặc MySQL + named volume + healthcheck |
| `api` hoặc `web` | App bạn (Node/Next) connect DB bằng service name |
| `redis` | Optional — ping được từ app hoặc `redis-cli` |

Thêm:

1. `.env.example` commit; `.env` ignore.  
2. `README-capstone.md`: lệnh up/down, URL, cách vào psql.  
3. Multi-stage **hoặc** tách rõ dev vs prod (document).  
4. `depends_on` + healthcheck.  
5. Trong `my-answer.md`: 5 câu tự hỏi-đáp (localhost? down -v? secret? layer cache? bind mount khi nào?).

## Bonus

- Redis cache key đơn giản  
- Adminer/TablePlus qua port db  
- Nối schema MiniShop từ `database-design`

## Rubric /20

Compose đúng 6 · Volume/health 4 · Env an toàn 4 · Dockerfile hợp lý 3 · Tài liệu 3.

[`solution.md`](./solution.md)
