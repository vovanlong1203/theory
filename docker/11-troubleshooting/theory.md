# 11 — Troubleshooting thường gặp

## 1. Quy trình debug

```text
docker compose ps
docker compose logs -f service
docker compose exec service sh
# kiểm tra env, ping host db, curl localhost:port trong container
```

---

## 2. Bảng lỗi hay gặp

| Hiện tượng | Nguyên nhân thường | Hướng xử lý |
|------------|-------------------|-------------|
| `port is already allocated` | Port host bận | Đổi `-p` hoặc tắt process cũ |
| API không nối DB | Dùng `localhost` thay vì `db` | Sửa connection string |
| DB chưa ready | App start sớm | healthcheck + retry |
| Permission denied volume | UID mismatch | user/chown (Linux) |
| Image build chậm | Mất cache layer | Sắp xếp COPY package trước |
| Thay code không thấy | Không mount / cache cũ | bind mount; rebuild |
| `env` không vào | Sai `env_file` path | Check compose + `.env` cùng project |
| Container exit ngay | CMD sai / crash | `logs` xem stack |
| `npm ci` fail trong build | Thiếu lockfile / platform | Commit lock; dùng slim nếu native |

---

## 3. Inspect

```bash
docker inspect container_name
docker compose exec api printenv DATABASE_URL
docker compose exec api wget -qO- http://localhost:3000/health || true
```

---

## 4. Reset sạch (cẩn thận)

```bash
docker compose down
docker compose down -v   # XÓA volume DB
docker compose up -d --build
```

---

## Checklist

- [ ] logs → exec → kiểm tra network/env  
- [ ] Biết bẫy localhost  
- [ ] Không `down -v` nhầm khi cần data  

→ [12 — Interview](../12-interview-qa/theory.md)
