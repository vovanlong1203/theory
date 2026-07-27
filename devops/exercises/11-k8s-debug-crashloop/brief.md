# Bài 11 — Thực hành: debug CrashLoopBackOff

**Thời gian:** 45–60 phút

## Việc phải làm

1. Tạo Deployment cố ý **crash**:

```yaml
command: ["sh", "-c", "echo boom; exit 1"]
image: busybox:1.36
```

2. `kubectl apply` → quan sát `CrashLoopBackOff` / `Error`.  
3. Chạy và **dán output** vào `my-answer.md`:
   - `kubectl get pods`
   - `kubectl describe pod <tên>`
   - `kubectl logs <tên>`
   - `kubectl logs <tên> --previous` (nếu có)
4. Sửa command thành `sleep 3600` → Pod Running.  
5. Viết 4 bước debug bạn sẽ nhớ khi gặp CrashLoop ở công ty.

[`solution.md`](./solution.md)
