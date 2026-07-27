# Bài 13 — Thực hành: Helm install (dùng chart có sẵn)

**Thời gian:** 45–60 phút · Cài [Helm](https://helm.sh/docs/intro/install/)

## Việc phải làm

1. `helm version` OK.  
2. Thêm repo bitnami (hoặc dùng `helm create` chart rỗng — ưu tiên bitnami nginx):

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

3. Cài nginx release tên `demo-nginx` vào namespace `helm-demo` (tạo ns trước).  
4. `helm list -n helm-demo`  
5. `kubectl get pods -n helm-demo`  
6. `helm uninstall demo-nginx -n helm-demo`  
7. `my-answer.md`: liệt kê 3 lệnh helm bạn vừa dùng + khi nào chọn Helm vs raw kubectl YAML.

> Nếu mạng chặn bitnami: `helm create mychart` rồi `helm install demo ./mychart -n helm-demo --create-namespace`.

[`solution.md`](./solution.md)
