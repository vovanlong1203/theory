# Docker + Docker Compose — Lý thuyết · Ví dụ · Thực hành

Mục tiêu mid: **đóng gói app**, chạy **nhiều service** (web + DB + Redis), hiểu volume/network/env — đủ làm việc với Next/API + Postgres/MySQL đã học.

> Note: [NOTES-hoc-va-khong-hoc.md](./NOTES-hoc-va-khong-hoc.md) · Phạm vi: [DOCKER-SCOPE.md](./DOCKER-SCOPE.md)  
> Tự làm: [HOC-TU-CODE.md](../HOC-TU-CODE.md)

## Cách học

1. Đọc chương → gõ lệnh ví dụ trên máy.  
2. Bài tập: [`exercises/`](./exercises/README.md) — **tự làm trước**, mới mở `solution.md`.  
3. Nối với `react-next` + `database-design` ở bài compose / capstone.

## Lý thuyết

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [Fundamentals](./01-fundamentals/theory.md) | Container vs VM, Docker giải quyết gì |
| 02 | [Images & containers](./02-images-containers/theory.md) | pull, run, ps, logs, exec |
| 03 | [Dockerfile](./03-dockerfile/theory.md) | FROM, COPY, RUN, CMD, .dockerignore |
| 04 | [Volumes](./04-volumes/theory.md) | persist data, bind mount |
| 05 | [Networking](./05-networking/theory.md) | port, bridge, DNS service name |
| 06 | [Compose basics](./06-compose-basics/theory.md) | compose.yaml, up/down |
| 07 | [Compose multi-service](./07-compose-multi-service/theory.md) | web+db+redis, depends_on, healthcheck |
| 08 | [Multi-stage & optimize](./08-multistage-optimize/theory.md) | nhỏ image, cache layer |
| 09 | [Env & config](./09-env-config/theory.md) | .env, secrets mindset |
| 10 | [Dev vs prod](./10-dev-prod-patterns/theory.md) | hot reload vs image prod |
| 11 | [Troubleshooting](./11-troubleshooting/theory.md) | debug thường gặp |
| 12 | [Interview Q&A](./12-interview-qa/theory.md) | câu hỏi PV |
| 13 | [Mid prep](./13-mid-level-prep/theory.md) | lộ trình + mock |

## Bài tập

| # | Bài |
|---|-----|
| 00–01 | Drills + chạy nginx |
| 02–03 | Dockerfile static / Node API |
| 04 | Volume persist |
| 05–07 | Compose web → web+db → Next+Postgres |
| 08 | Multi-stage |
| 09 | Capstone stack |

## Tiến độ gợi ý

| Tuần | Việc |
|------|------|
| 1 | Ch.01–05 + bài 00–04 |
| 2 | Ch.06–09 + bài 05–08 |
| 3 | Ch.10–13 + bài 09 + ôn PV |

**Tiếp theo:** [devops/](../devops/) — YAML · CI/CD (GitHub Actions) · Kubernetes.
