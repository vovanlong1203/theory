# Note — Nên học / Không học (YAML · CI/CD · K8s · Mid)

> Doanh nghiệp cần: **đọc/sửa YAML**, **pipeline build-test-image**, **deploy Deployment+Service cơ bản** — không cần CKA ngày đầu.

---

## Nên học

| Nội dung | Vì sao |
|----------|--------|
| YAML indent, list, map, multiline, anchor ý | Compose, Actions, K8s đều YAML |
| GitHub Actions: trigger, job, step, secret | CI phổ biến nhất với git hosting |
| Build Docker trong CI + push registry | Nối chapter Docker |
| K8s: Pod, Deployment, Service, ConfigMap, Secret | Đơn vị deploy chuẩn |
| kubectl apply/get/logs/describe | Debug hàng ngày |
| probes + rolling update ý | Deploy không downtime cơ bản |
| Khác Compose vs K8s | Không nhầm localhost / service DNS |

---

## Không học sớm

| Nội dung | Lý do |
|----------|--------|
| Operators / CRD tự viết | Nâng cao |
| Service mesh (Istio/Linkerd) | Quá sớm |
| Helm chart phức tạp / chart museum admin | Thực hành: **install chart có sẵn** (bài 13); tự viết chart lớn để sau |
| ArgoCD/Flux sâu (GitOps full) | Học sau; tạm dùng apply + Kustomize (bài 12) |
| Multi-cluster, federation | SRE |
| Jenkins Groovy khổng lồ (trừ JD) | Ưu tiên Actions trước |
| Thuộc mọi API K8s | Tra docs |
| Tự build cluster kubeadm production | Dùng kind/minikube/local + cloud managed |
| Terraform cả cloud (IaC rộng) | Repo/lộ trình riêng nếu cần |

---

## Thứ tự

```text
docker/ xong Compose
  → YAML 01–02
  → CI/CD 03–05
  → K8s 06–10
  → bài tập + PV
```
