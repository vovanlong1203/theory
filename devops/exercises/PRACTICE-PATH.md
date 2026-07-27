# Lộ trình thực hành (tay-on)

> Mỗi bài: copy [`_template.md`](./_template.md) → `my-answer.md`.  
> [HOC-TU-CODE](../../HOC-TU-CODE.md) — tự làm trước solution.

## Lịch 10 buổi (≈ 1.5–3h/buổi)

| Buổi | Bài | Việc tay |
|------|-----|----------|
| 1 | 00 → 01 | Viết YAML + sửa Compose chạy nginx |
| 2 | 02 | Push workflow CI lên GitHub, thấy dấu ✓ |
| 3 | 03 | Build-push image (hoặc dry-run đúng YAML) |
| 4 | 04 → 05 | kind/minikube: Deploy+Svc+Config/Secret |
| 5 | 06 | Probes: phá rồi sửa, ghi nhận xét |
| 6 | 08 | Multi-doc YAML K8s một file |
| 7 | 09 | Actions + service Postgres (integration) |
| 8 | 10 → 11 | Rollout/undo + debug CrashLoop |
| 9 | 12 → 13 | Kustomize overlay + Helm install demo |
| 10 | 07 + 14 | Capstone CI→K8s + chuyển Compose→K8s MiniShop |

## Checklist máy

- [ ] Docker Desktop / Engine  
- [ ] `kubectl`  
- [ ] `kind` **hoặc** `minikube`  
- [ ] Tài khoản GitHub (Actions)  
- [ ] (Optional) `helm`
