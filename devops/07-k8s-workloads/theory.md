# 07 — Pod · ReplicaSet · Deployment

## 1. Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-once
spec:
  containers:
    - name: api
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
```

Ít khi apply Pod trần trên prod — dùng **Deployment**.

---

## 2. Deployment

Giữ `replicas` Pod theo template; rolling update khi đổi image.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: ghcr.io/you/api:abc123
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              memory: "256Mi"
```

`selector.matchLabels` phải khớp `template.metadata.labels`.

---

## 3. ReplicaSet

Deployment quản lý ReplicaSet — bạn ít sửa RS trực tiếp.

---

## 4. Lệnh

```bash
kubectl apply -f deploy.yaml
kubectl get deploy,pods -l app=api
kubectl rollout status deploy/api
kubectl set image deploy/api api=ghcr.io/you/api:newsha
kubectl rollout undo deploy/api
```

---

## 5. Probes (chi tiết ch.10)

- **readiness**: sẵn sàng nhận traffic chưa  
- **liveness**: có cần restart không  

---

## Checklist

- [ ] Viết Deployment 2 replicas  
- [ ] Labels khớp selector  
- [ ] `rollout status` / undo  

→ [08 — Service & Ingress](../08-k8s-service-ingress/theory.md)
