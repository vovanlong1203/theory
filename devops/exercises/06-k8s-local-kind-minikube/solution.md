# Đáp án 06

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 2
  periodSeconds: 5
livenessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 10
```

Sai path readiness → Pod Running nhưng 0/1 Ready, Service không gửi traffic.  
Sai liveness nặng → restart / CrashLoop.
