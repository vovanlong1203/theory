# 06 — Kubernetes fundamentals

## 1. K8s là gì?

Hệ **điều phối container** trên nhiều máy: lên lịch Pod, restart khi chết, scale, service discovery, rolling update.

Compose = một máy/đơn giản.  
K8s = cluster, declarative, self-heal cơ bản.

---

## 2. Thành phần (đủ mid)

| Thành phần | Việc |
|------------|------|
| **Control plane** | API server, scheduler, controllers |
| **Node (worker)** | Chạy Pod (kubelet + runtime) |
| **kubectl** | CLI nói chuyện API |
| **Pod** | Đơn vị nhỏ nhất: 1+ container chia network |

Bạn ít tự cài control plane — dùng **kind**, **minikube**, hoặc GKE/EKS/AKS.

---

## 3. Declarative

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl describe pod NAME
kubectl logs NAME
kubectl delete -f deployment.yaml
```

Muốn state trong git → apply lại (GitOps ý tưởng).

---

## 4. Namespace

```bash
kubectl get ns
kubectl apply -f app.yaml -n staging
```

Tách môi trường/logical group.

---

## 5. Local học

| Tool | Ý |
|------|---|
| **kind** | K8s trong Docker — nhẹ, CI-friendly |
| **minikube** | VM/docker driver phổ biến |

```bash
kind create cluster
kubectl cluster-info
```

---

## 6. Compose vs K8s (nhớ)

| Compose | K8s |
|---------|-----|
| `services.api` | Deployment + Service |
| `ports: "3000:3000"` | Service + (Ingress/NodePort) |
| `environment` | env / ConfigMap / Secret |
| DNS tên service | DNS `service.namespace.svc` |

---

## Checklist

- [ ] Biết Pod / Node / kubectl apply  
- [ ] Tạo được cluster local  
- [ ] Không coi K8s = “Compose lớn hơn một chút” mà không học Service  

→ [07 — Workloads](../07-k8s-workloads/theory.md)
