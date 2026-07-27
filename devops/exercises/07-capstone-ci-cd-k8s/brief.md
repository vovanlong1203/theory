# Bài 07 — Capstone: CI → Image → K8s

## Deliverables

1. App nhỏ (nginx static hoặc Node `/health`).  
2. Dockerfile (+ multi-stage nếu Node).  
3. `.github/workflows/ci.yml`: test (có thể no-op/`curl` health build) **rồi** build-push image tag sha.  
4. Manifests K8s: Deployment + Service + ConfigMap; Secret hướng dẫn tạo bằng kubectl (không commit secret thật).  
5. `README-capstone.md`:  
   - chạy CI  
   - load image vào kind (`kind load docker-image`) **hoặc** pull GHCR  
   - `kubectl apply`  
   - port-forward kiểm tra  
6. `my-answer.md`: sơ đồ 5 bước pipeline + khác Compose.

## Rubric /20

YAML đúng 4 · CI 5 · K8s manifest 5 · Probes/config 3 · Docs 3

[`solution.md`](./solution.md)
