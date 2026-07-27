# 10 — Probes · Rolling update · Health

## 1. Readiness vs Liveness vs Startup

| Probe | Ý |
|-------|---|
| **readinessProbe** | Chưa ready → không nhận traffic (Service cắt endpoint) |
| **livenessProbe** | Fail lâu → kubelet restart container |
| **startupProbe** | App chậm boot — tránh liveness giết sớm |

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 5
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 15
  periodSeconds: 10
```

App cần endpoint `/health` (như bài Docker API).

---

## 2. Rolling update (mặc định Deployment)

Đổi image → tạo Pod mới dần, Pod cũ terminate — giảm downtime.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
```

```bash
kubectl rollout status deploy/api
kubectl rollout history deploy/api
kubectl rollout undo deploy/api
```

---

## 3. CrashLoopBackOff

Pod start → crash → restart liên tục.

```bash
kubectl describe pod ...
kubectl logs ...
kubectl logs ... --previous
```

Hay gặp: sai env, không connect DB, command sai.

---

## 4. Resources

`requests` = scheduler đặt Pod.  
`limits` = trần (OOMKill nếu vượt memory).

---

## Checklist

- [ ] readiness ≠ liveness  
- [ ] rollout undo  
- [ ] Debug CrashLoop bằng describe/logs  

→ [11 — Interview](../11-interview-qa/theory.md)
