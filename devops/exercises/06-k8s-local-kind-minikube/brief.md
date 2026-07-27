# Bài 06 — Probes trên cluster local

1. Deployment image nginx (hoặc API có `/health`).  
2. Thêm `readinessProbe` + `livenessProbe` `httpGet` path `/` port 80 (nginx).  
3. `kubectl apply` + `kubectl get pods` READY 1/1.  
4. Cố ý sai path probe → quan sát Pod không Ready / restart (rồi sửa lại).  
5. `my-answer.md`: readiness fail khác liveness fail thế nào (quan sát của bạn).

[`solution.md`](./solution.md)
