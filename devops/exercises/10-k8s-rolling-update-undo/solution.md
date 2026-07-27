# Đáp án 10

```bash
kubectl apply -f roll.yaml   # replicas 3, app=roll
kubectl set image deploy/roll nginx=nginx:1.26-alpine
kubectl rollout status deploy/roll
kubectl rollout history deploy/roll
kubectl rollout undo deploy/roll
kubectl get deploy roll -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Trong RollingUpdate mặc định thường thấy Pod mới tạo trước (surge) nên tạm thời có thể > 3 Pod.
