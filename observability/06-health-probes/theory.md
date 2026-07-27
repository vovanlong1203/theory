# 06 — Health · readiness

| Probe | Ý |
|-------|---|
| **Liveness** | process chết → restart |
| **Readiness** | sẵn sàng nhận traffic (DB migrate xong, dependency OK) |
| **Startup** | app chậm boot |

`/health/live` nhẹ; `/health/ready` check DB. Ready fail → gỡ khỏi LB, **không** restart loop.

→ [07](../07-alerting/theory.md)
