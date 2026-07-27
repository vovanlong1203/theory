# 08 — Service & Ingress

Pod IP đổi khi recreate → cần **Service** ổn định.

---

## 1. Service ClusterIP (mặc định)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 3000
```

Trong cluster: `http://api` hoặc `http://api.default.svc.cluster.local`.

---

## 2. NodePort / LoadBalancer

- **NodePort**: mở port trên node (học/local).  
- **LoadBalancer**: cloud cấp IP ngoài.  

---

## 3. Ingress

HTTP routing host/path → Service (cần Ingress Controller: nginx, traefik…).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
spec:
  rules:
    - host: api.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
```

Local kind: cài ingress controller riêng — bài tập có hướng dẫn nhẹ.

---

## 4. Port mental model

```text
Internet → Ingress → Service:80 → Pod:containerPort
```

---

## Checklist

- [ ] Service selector = pod labels  
- [ ] Phân biệt ClusterIP vs Ingress  
- [ ] `targetPort` = containerPort app  

→ [09 — Config & Secrets](../09-k8s-config-secrets/theory.md)
