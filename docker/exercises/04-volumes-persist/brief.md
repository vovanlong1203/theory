# Bài 04 — Volume Postgres

1. `docker volume create pgdata`.  
2. Chạy postgres:16-alpine với volume `pgdata`, password/env DB `minishop`, port 5432.  
3. `exec psql` tạo bảng `notes(id serial, body text)`, insert 1 row.  
4. `docker rm -f` container.  
5. Chạy lại **cùng volume** — select thấy data còn.  
6. Viết vì sao data còn.

[`solution.md`](./solution.md)
