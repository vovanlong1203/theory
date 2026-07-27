# 11 — Interview YAML · CI/CD · Kubernetes (Mid)

### YAML
**Q1.** Vì sao indent quan trọng? **Đ:** Cấu trúc cây; Tab thường lỗi.  
**Q2.** List vs map? **Đ:** `- item` vs `key: value`.  
**Q3.** `apiVersion`/`kind` thuộc hệ nào? **Đ:** Kubernetes manifest.

### CI/CD
**Q4.** CI khác CD? **Đ:** CI integrate/test; CD giao/deploy.  
**Q5.** Secret trong Actions? **Đ:** Repo secrets, không commit.  
**Q6.** Tag image thế nào? **Đ:** git sha / semver; tránh chỉ latest prod.  
**Q7.** `needs:`? **Đ:** Job phụ thuộc job khác.  
**Q8.** Cache npm trong CI để làm gì? **Đ:** Nhanh hơn, giảm download.

### Kubernetes
**Q9.** Pod vs Deployment? **Đ:** Pod instance; Deployment quản lý replicas + rollout.  
**Q10.** Service để làm gì? **Đ:** IP/DNS ổn định tới Pod.  
**Q11.** ClusterIP vs Ingress? **Đ:** Trong cluster vs HTTP routing ngoài.  
**Q12.** ConfigMap vs Secret? **Đ:** Config thường vs dữ liệu nhạy cảm.  
**Q13.** readiness vs liveness? **Đ:** Traffic vs restart.  
**Q14.** Label selector? **Đ:** Service/Deployment chọn Pod bằng label.  
**Q15.** CrashLoopBackOff debug? **Đ:** describe + logs + --previous.  
**Q16.** Compose khác K8s? **Đ:** Scale/orchestration/declarative cluster.  
**Q17.** `kubectl apply` idempotent? **Đ:** Áp state mong muốn, chạy lại được.  
**Q18.** Rolling update? **Đ:** Thay Pod dần, giảm downtime.  
**Q19.** Namespace? **Đ:** Cô lập logic resources.  
**Q20.** Khi nào chưa cần K8s? **Đ:** App nhỏ, 1 VM Compose/PaaS đủ.

Thêm: [full-question-bank.md](./full-question-bank.md)
