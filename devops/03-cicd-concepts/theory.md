# 03 — CI/CD concepts

## 1. CI vs CD

| | Ý |
|--|---|
| **CI** Continuous Integration | Mỗi push/PR: build + test (+ lint) tự động |
| **CD** Continuous Delivery/Deploy | Sau CI: tạo artifact/image; Delivery = sẵn sàng release; Deploy = lên môi trường |

Mid thường làm: **CI chắc** + deploy staging tự động / production có approve.

---

## 2. Pipeline điển hình fullstack

```text
checkout → install → lint → test → build app
       → build docker image → push registry
       → (optional) deploy K8s / compose host
```

---

## 3. Thuật ngữ

| Term | Ý |
|------|---|
| **Trigger** | `push`, `pull_request`, `schedule` |
| **Job** | Nhóm step chạy trên 1 runner (có thể song song) |
| **Step** | Một lệnh / một action |
| **Artifact** | File giữ lại (coverage, build) |
| **Secret** | Token registry, không log |
| **Cache** | `node_modules` / docker layer — tăng tốc |
| **Environment** | staging/production + protection rules |

---

## 4. Nguyên tắc tốt

1. PR phải xanh trước khi merge (branch protection).  
2. Không lưu secret trong repo.  
3. Pin version action (`@v4`) — tránh `@master`.  
4. Fail fast: lint/test trước build image nặng.  
5. Image tag: `git sha` hoặc semver — không chỉ `latest` trên prod.

---

## Checklist

- [ ] Vẽ được pipeline 5–7 bước cho MiniShop  
- [ ] Phân biệt CI và deploy  

→ [04 — GitHub Actions](../04-github-actions/theory.md)
