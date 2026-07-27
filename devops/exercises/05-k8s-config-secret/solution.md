# Đáp án 05

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo-config
data:
  MESSAGE: hello-from-cm
---
apiVersion: v1
kind: Secret
metadata:
  name: demo-secret
type: Opaque
stringData:
  API_KEY: dev-not-real
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: box
          image: busybox:1.36
          command: ["sh", "-c", "printenv MESSAGE API_KEY && sleep 3600"]
          envFrom:
            - configMapRef:
                name: demo-config
            - secretRef:
                name: demo-secret
```
