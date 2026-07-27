# Bài 12 — Thực hành: Kustomize overlays

**Thời gian:** 60–90 phút · Cần `kubectl` (kustomize built-in)

## Cấu trúc bắt buộc

```text
kustomize-demo/
  base/
    deployment.yaml    # nginx, replicas 1
    service.yaml
    kustomization.yaml
  overlays/
    staging/
      kustomization.yaml   # replicas 2, namePrefix staging-
    production/
      kustomization.yaml   # replicas 3, namePrefix prod-
```

## Việc phải làm

1. `kubectl kustomize overlays/staging` in ra YAML đã merge.  
2. `kubectl apply -k overlays/staging` lên kind/minikube.  
3. `kubectl get deploy` thấy prefix staging.  
4. Apply production overlay (namespace khác **hoặc** xóa staging trước — ghi rõ bạn chọn gì).  
5. `my-answer.md`: Kustomize khác Helm ở điểm nào (2 câu)?

[`solution.md`](./solution.md)
