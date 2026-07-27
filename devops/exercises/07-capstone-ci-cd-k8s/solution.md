# Gợi ý capstone — checklist

```text
Repo
├── app/ Dockerfile
├── .github/workflows/ci.yml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
└── README-capstone.md
```

Pipeline:

```text
push → checkout → test → buildx → login ghcr → push :sha
local: kind load / pull → kubectl apply → port-forward
```

Kind load (khi chưa push):

```bash
docker build -t demo-api:dev .
kind load docker-image demo-api:dev
# image: demo-api:dev + imagePullPolicy: IfNotPresent
```

Khác Compose: không `ports: host:container` kiểu Compose; dùng Service + port-forward/Ingress; scale bằng replicas; self-heal Pod.
