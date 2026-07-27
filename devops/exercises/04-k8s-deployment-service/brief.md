# Bài 04 — Deployment + Service

1. Cài kind hoặc minikube; `kubectl cluster-info` OK.  
2. Viết `deploy.yaml`: Deployment `demo` image `nginx:1.27-alpine`, replicas 2, labels `app: demo`.  
3. Service ClusterIP port 80 → targetPort 80, selector `app: demo`.  
4. `kubectl apply -f deploy.yaml` (multi-doc OK).  
5. `kubectl get pods,svc` — 2 pod Running.  
6. `kubectl port-forward svc/demo 8080:80` — mở được nginx.

[`solution.md`](./solution.md)
