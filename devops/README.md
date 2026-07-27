# YAML · CI/CD · Kubernetes — Curriculum mid

Sau Docker/Compose: học **YAML chắc**, **CI/CD (GitHub Actions)**, **Kubernetes đủ dùng** (deploy app đã đóng image).

> Note: [NOTES-hoc-va-khong-hoc.md](./NOTES-hoc-va-khong-hoc.md) · [DEVOPS-SCOPE.md](./DEVOPS-SCOPE.md)  
> Tự làm: [HOC-TU-CODE.md](../HOC-TU-CODE.md) · Nền: [docker/](../docker/)

## Lộ trình lý thuyết

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [YAML fundamentals](./01-yaml-fundamentals/theory.md) | Cú pháp, indent, kiểu dữ liệu |
| 02 | [YAML trong Compose/CI/K8s](./02-yaml-in-compose-ci-k8s/theory.md) | Pattern file thực tế |
| 03 | [CI/CD concepts](./03-cicd-concepts/theory.md) | Pipeline, stage, artifact |
| 04 | [GitHub Actions](./04-github-actions/theory.md) | workflow, job, step |
| 05 | [CI build & registry](./05-cicd-docker-registry/theory.md) | build image, push GHCR/Docker Hub |
| 06 | [K8s fundamentals](./06-k8s-fundamentals/theory.md) | cluster, node, kubectl |
| 07 | [Workloads](./07-k8s-workloads/theory.md) | Pod, Deployment, ReplicaSet |
| 08 | [Service & Ingress](./08-k8s-service-ingress/theory.md) | ClusterIP, NodePort, Ingress |
| 09 | [Config & Secrets](./09-k8s-config-secrets/theory.md) | ConfigMap, Secret, envFrom |
| 10 | [Rollout & probes](./10-k8s-rollout-health/theory.md) | rolling update, readiness/liveness |
| 11 | [Interview Q&A](./11-interview-qa/theory.md) | PV DevOps mid |
| 12 | [Mid prep](./12-mid-level-prep/theory.md) | Lịch + mock |

## Thực hành

| Tài liệu | Nội dung |
|----------|----------|
| [`exercises/README.md`](./exercises/README.md) | **15 bài** (00–14) |
| [`exercises/PRACTICE-PATH.md`](./exercises/PRACTICE-PATH.md) | Lịch **10 buổi** tay-on |

Nhóm A `00–07` nền · Nhóm B `08–14` lab thêm (Postgres CI, rollout, CrashLoop, Kustomize, Helm, Compose→K8s).

## Tiến độ

| Tuần | Việc |
|------|------|
| 1 | YAML + CI theory + bài 00–03, 09 |
| 2 | K8s theory + bài 04–06, 08, 10–11 |
| 3 | Bài 12–13 + capstone 07 + lab 14 + PV |

**Thứ tự học tổng:** `database-design` / `react-next` → `docker` → `devops` → [**redis-messaging**](../redis-messaging/).
