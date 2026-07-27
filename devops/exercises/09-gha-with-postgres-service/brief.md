# Bài 09 — Thực hành: CI có Postgres service

**Thời gian:** 60–90 phút

## Việc phải làm

1. Repo Node nhỏ: script `npm test` chạy lệnh kết nối Postgres (dùng `pg` hoặc `psql` trong step).  
   Tối thiểu: step `run` dùng `psql` hoặc Node script `SELECT 1`.
2. Workflow GitHub Actions khai báo:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    env:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: testdb
    ports:
      - 5432:5432
    options: >-
      --health-cmd "pg_isready -U postgres"
      --health-interval 5s
      --health-timeout 5s
      --health-retries 10
```

3. `DATABASE_URL=postgres://postgres:postgres@localhost:5432/testdb` trên job.  
4. Job fail nếu không connect được DB.  
5. Push và để Actions chạy xanh.

## Gợi ý Node siêu ngắn

```js
// scripts/db-check.js
const { Client } = require("pg");
(async () => {
  const c = new Client({ connectionString: process.env.DATABASE_URL });
  await c.connect();
  const r = await c.query("SELECT 1 AS ok");
  console.log(r.rows);
  await c.end();
})();
```

[`solution.md`](./solution.md)
