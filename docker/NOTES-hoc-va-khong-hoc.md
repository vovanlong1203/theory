# Note — Nên học / Không học (Docker · Mid)

> Doanh nghiệp cần: **chạy được app + DB local/staging bằng Compose**, đọc được Dockerfile đồng nghiệp — không cần trở thành platform engineer.

---

## Nên học (có trong curriculum)

| Nội dung | Vì sao |
|----------|--------|
| Image vs container, lifecycle | Nền tảng mọi lệnh |
| Dockerfile thực dụng (Node/Next/static) | Build app của bạn |
| `.dockerignore`, layer cache | Build nhanh, image gọn |
| Volume + bind mount | Giữ data Postgres; hot reload code |
| Port mapping, bridge network | Web gọi DB theo tên service |
| Docker Compose multi-service | Stack thật: app + db + redis |
| `depends_on` + healthcheck | Tránh app start trước DB sẵn sàng |
| Env file / không hardcode secret | An toàn cơ bản |
| Multi-stage build | Image prod nhỏ |
| Debug: logs, exec, inspect | Tự cứu khi container chết |
| Dev vs prod khác nhau thế nào | Không dùng `nodemon` image lên prod |

---

## Không học sớm (ngoài scope mid)

| Nội dung | Lý do |
|----------|--------|
| Kubernetes sâu ngay trong folder docker | Học K8s ở [devops/](../devops/) sau khi Compose vững; Helm/Operator vẫn để sau |
| Docker Swarm chi tiết | Ít dùng hơn K8s/Compose |
| Tự build base OS image từ zero | Dùng official image |
| Thuộc mọi flag `docker` hiếm | Tra `--help` / docs |
| Service mesh, Istio | Quá sớm |
| Registry HA / Harbor admin | Ops chuyên |
| Kata/gVisor, runtime sâu | Security chuyên |
| Viết CNCF hết ecosystem | Lệch mục tiêu |

---

## Thứ tự

```text
01–05 lệnh + Dockerfile + volume/net
  → 06–07 Compose
  → 08–10 optimize + env + dev/prod
  → 11 debug → 12–13 PV
Bài tập tự gõ lệnh (HOC-TU-CODE)
```

## Nối repo khác

- `database-design` → Postgres/MySQL trong Compose  
- `react-next` → Dockerfile Next + `compose` với DB  
