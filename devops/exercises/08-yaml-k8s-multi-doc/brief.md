# Bài 08 — Thực hành: multi-doc K8s một file

**Thời gian:** 45–60 phút · Cluster local đã có

## Việc phải làm

1. Tạo `app-all.yaml` gồm **3 document** (`---`):
   - ConfigMap `web-config` key `TITLE=MiniShop`
   - Deployment `web` (nginx), replicas 2, label `app: web`
   - Service `web` ClusterIP 80→80
2. Mount ConfigMap thành **file** trong Pod:  
   `volumeMount` path `/usr/share/nginx/html/title.txt` (hoặc mount cả dir + giữ index — được phép cách đơn giản: env cũng OK nếu mount file khó; ưu tiên volume):
   - Cách đạt điểm cao: `subPath` file từ CM vào container.
3. `kubectl apply -f app-all.yaml`  
4. `kubectl get deploy,svc,cm`  
5. `port-forward` + chứng minh CM tồn tại (`kubectl get cm web-config -o yaml`).

## Deliverable

`my-answer.md` + lệnh đã chạy + screenshot/text output `kubectl get`.

[`solution.md`](./solution.md)
