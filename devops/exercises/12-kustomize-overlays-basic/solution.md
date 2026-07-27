# Đáp án 12

`base/kustomization.yaml`:
```yaml
resources:
  - deployment.yaml
  - service.yaml
```

`overlays/staging/kustomization.yaml`:
```yaml
resources:
  - ../../base
namePrefix: staging-
replicas:
  - name: web
    count: 2
```

```bash
kubectl kustomize overlays/staging
kubectl apply -k overlays/staging
```

Kustomize: overlay YAML thuần, không template language.  
Helm: chart + values template — đóng gói app phức tạp hơn.
