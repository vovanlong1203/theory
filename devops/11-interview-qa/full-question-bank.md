# Ngân hàng PV bổ sung — YAML / Actions / K8s

**Y1.** Multiline `|` vs `>`? **Đ:** `|` giữ newline; `>` fold.  
**Y2.** Multi-doc `---`? **Đ:** Nhiều resource một file.  
**C1.** Branch protection? **Đ:** Require CI xanh trước merge.  
**C2.** Matrix strategy? **Đ:** Chạy nhiều phiên bản.  
**C3.** OIDC deploy cloud? **Đ:** Biết tên — thay long-lived key.  
**K1.** ReplicaSet? **Đ:** Đảm bảo số Pod; do Deployment quản.  
**K2.** requests vs limits? **Đ:** Đặt lịch vs trần.  
**K3.** Headless service? **Đ:** Biết tên — DNS từng Pod.  
**K4.** StatefulSet vs Deployment? **Đ:** Stateful identity/volume — DB hay dùng (managed DB thường ngoài cluster).  
**K5.** PVC? **Đ:** Persistent volume claim — biết ý.  
**K6.** HPA? **Đ:** Autoscaling theo metric — biết tên.  
**K7.** kubeconfig? **Đ:** Context cluster/user.  
**K8.** liveness sai hại? **Đ:** Restart liên tục khi endpoint “nặng”.  
**K9.** imagePullPolicy? **Đ:** Always/IfNotPresent.  
**K10.** Kustomize? **Đ:** Overlay YAML không template — biết tên vs Helm.

Mini mock: viết Deployment+Service từ đầu + giải thích pipeline build-push.
