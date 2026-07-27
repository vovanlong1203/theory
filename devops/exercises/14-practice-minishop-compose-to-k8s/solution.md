# Gợi ý bài 14 — hướng làm được

## Phương án A (đơn giản, khuyến nghị lần đầu)

- Postgres: `docker compose` trên host port `5432`  
- API image load vào kind  
- `DATABASE_URL` dùng IP host từ Pod kind — **khó/khác OS**

## Phương án B (dễ reproduce hơn)

Cả `api` + `db` trên kind:

```text
k8s/
  namespace.yaml
  db-deployment.yaml   # postgres + emptyDir (học, không prod)
  db-service.yaml      # ClusterIP db:5432
  api-deployment.yaml  # DATABASE_URL=postgres://...@db:5432/minishop
  api-service.yaml
  configmap.yaml
  secret.yaml          # tạo bằng kubectl, không commit password
```

```bash
docker build -t minishop-api:local ./api
kind load docker-image minishop-api:local
kubectl apply -f k8s/
kubectl -n minishop port-forward svc/api 3000:3000
curl localhost:3000/health
```

## CI phác thảo

`test` job → `docker` job push GHCR → (manual) cập nhật image Deployment.

## Compose vs K8s

| Compose | K8s |
|---------|-----|
| `depends_on` + health | probes + restart Policy |
| service name `db` | Service `db` |
| `ports` publish | port-forward / Ingress |
