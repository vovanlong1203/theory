# Đáp án 08

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  TITLE: MiniShop
  title.txt: "MiniShop\n"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: cfg
              mountPath: /usr/share/nginx/html/title.txt
              subPath: title.txt
      volumes:
        - name: cfg
          configMap:
            name: web-config
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f app-all.yaml
kubectl exec deploy/web -- cat /usr/share/nginx/html/title.txt
```
