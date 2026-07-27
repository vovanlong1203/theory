# Bài 10 — Thực hành: rolling update + undo

**Thời gian:** 45–60 phút

## Việc phải làm

1. Deployment `roll` image `nginx:1.27-alpine`, replicas **3**.  
2. Ghi nhận: `kubectl get pods -l app=roll -w` (terminal riêng).  
3. Đổi image → `nginx:1.26-alpine` bằng một trong hai cách:
   - sửa YAML + apply, hoặc  
   - `kubectl set image deploy/roll nginx=nginx:1.26-alpine`
4. `kubectl rollout status deploy/roll`  
5. `kubectl rollout history deploy/roll`  
6. `kubectl rollout undo deploy/roll` — về image trước.  
7. Trong `my-answer.md`: trong lúc rollout, có lúc số Pod > 3 không? (maxSurge)

[`solution.md`](./solution.md)
