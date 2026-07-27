# Đáp án 11

```bash
kubectl get pods
kubectl describe pod POD
kubectl logs POD
kubectl logs POD --previous
```

`describe` → Events (OOM, probe, pull).  
`logs` → stdout app.  
`--previous` → log container trước khi restart.

4 bước nhớ: get → describe Events → logs → logs --previous → sửa image/env/command/probe.
