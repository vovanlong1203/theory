# Đáp án 13

```bash
kubectl create namespace helm-demo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install demo-nginx bitnami/nginx -n helm-demo
helm list -n helm-demo
kubectl get pods -n helm-demo
helm uninstall demo-nginx -n helm-demo
```

Hoặc:
```bash
helm create mychart
helm install demo ./mychart -n helm-demo --create-namespace
```

Helm: đóng gói/cài app phức tạp có values.  
Raw YAML/Kustomize: app nhỏ, kiểm soát từng dòng.
