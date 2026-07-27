# Bài 14 — Thực hành lớn: Compose → Kubernetes (MiniShop)

**Thời gian:** 3–5 giờ · Nối `docker/` + `devops/`

## Bối cảnh

Bạn đã có (hoặc viết lại tối giản) Compose:

- `api` / `web`  
- `db` (Postgres)  

Giờ chuyển **phần stateless** lên K8s. DB: giữ Compose/local **hoặc** Postgres ngoài cluster (khuyến nghị học: DB vẫn docker compose, API trên kind).

## Việc phải làm

### A. Compose (baseline)

1. `compose.yaml`: `db` + `api`, volume, healthcheck, `.env.example`.  
2. `docker compose up -d --build` — `/health` OK.

### B. Image

3. Tag image `minishop-api:local`.  
4. `kind load docker-image minishop-api:local` (hoặc minikube image load).

### C. K8s

5. Namespace `minishop`.  
6. ConfigMap + Secret (DATABASE_URL trỏ DB — nếu DB trên host/kind network: dùng `host.docker.internal` / IP kind — **ghi rõ cách bạn nối**).  
   Cách đơn giản được chấp nhận: API + DB **cùng kind** bằng Deployment Postgres học (ephemeral OK) **hoặc** chỉ deploy nginx frontend + document DB ngoài.  
7. Deployment API replicas 2 + Service + readiness `/health` nếu có.  
8. `kubectl port-forward` chứng minh.

### D. CI phác thảo

9. Workflow file (có thể chưa push): test → build image tag sha.

### E. Báo cáo

`my-answer.md` bắt buộc có:

- Sơ đồ Compose vs K8s  
- Connection string bạn dùng  
- Lệnh reproduce từ zero  
- 3 vấn đề đã gặp + cách xử lý  

[`solution.md`](./solution.md)
