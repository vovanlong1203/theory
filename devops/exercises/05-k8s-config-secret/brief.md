# Bài 05 — ConfigMap + Secret

1. ConfigMap `demo-config`: `MESSAGE=hello-from-cm`.  
2. Secret `demo-secret`: `API_KEY=dev-not-real` (stringData).  
3. Sửa Deployment: envFrom cả hai; image có thể dùng `nginx` + command in env (hoặc busybox) — mục tiêu `printenv` thấy biến.  
4. Cách chứng minh: `kubectl exec deploy/demo -- printenv MESSAGE API_KEY`.  
5. Ghi chú: secret này chỉ học — không dùng key thật.

[`solution.md`](./solution.md)
