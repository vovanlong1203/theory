# 09 — ConfigMap & Secret

## 1. ConfigMap — config không nhạy cảm

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  NODE_ENV: production
  LOG_LEVEL: info
```

---

## 2. Secret — nhạy cảm (base64 trong etcd — vẫn phải RBAC)

```bash
kubectl create secret generic api-secret \
  --from-literal=DATABASE_URL='postgres://...'
```

Hoặc YAML `stringData:` (kubectl convert khi apply):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-secret
type: Opaque
stringData:
  DATABASE_URL: postgres://user:pass@db:5432/app
```

**Không commit secret thật** lên git public. Dùng sealed-secrets/SOPS/external secrets sau này.

---

## 3. Gắn vào Pod

```yaml
spec:
  containers:
    - name: api
      envFrom:
        - configMapRef:
            name: api-config
        - secretRef:
            name: api-secret
```

Hoặc `env` từng key `valueFrom`.

---

## 4. So Compose `.env`

| Compose | K8s |
|---------|-----|
| `.env` / environment | ConfigMap + Secret |
| File trên host | Object cluster |

---

## Checklist

- [ ] ConfigMap vs Secret  
- [ ] envFrom  
- [ ] Không push secret production lên GitHub public  

→ [10 — Rollout & probes](../10-k8s-rollout-health/theory.md)
