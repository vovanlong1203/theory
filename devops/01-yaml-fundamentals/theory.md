# 01 — YAML fundamentals

YAML = “JSON dễ đọc cho người”, dùng khắp Compose, K8s, GitHub Actions, CI.

---

## 1. Quy tắc vàng

1. **Indent bằng space** (2 space phổ biến) — **không Tab**.  
2. Cùng cấp phải thẳng cột.  
3. Key: `key: value` (có dấu cách sau `:`).  
4. Comment: `# ...`

```yaml
name: minishop
port: 3000
enabled: true
```

---

## 2. Kiểu dữ liệu

| YAML | Ý |
|------|---|
| `string` / `'quoted'` / `"quoted"` | Chuỗi |
| `42` / `3.14` | Số |
| `true` / `false` | Boolean |
| `null` / `~` | Null |
| `\|` block | Multiline giữ newline |
| `>` folded | Multiline gộp dòng |

```yaml
description: |
  Dòng 1
  Dòng 2
```

Chuỗi nhìn giống số/bool → quote: `"3000"`, `"true"`.

---

## 3. List & map

```yaml
# list
ports:
  - 3000
  - 5432

# list of maps
env:
  - name: NODE_ENV
    value: production
  - name: PORT
    value: "3000"

# nested map
service:
  image: nginx:alpine
  ports:
    - "8080:80"
```

Flow style (ít dùng dài): `[1, 2]`, `{ a: 1 }`.

---

## 4. Lỗi hay gặp

| Lỗi | Nguyên nhân |
|-----|-------------|
| Parse error indent | Tab / lệch cột |
| Value bị cắt | Quên quote chuỗi có `:` |
| Boolean bất ngờ | `yes`/`no`/`on` tùy parser — nên `true`/`false` |

Validate nhanh: [yamllint](https://yamllint.readthedocs.io/) hoặc paste VS Code YAML extension.

---

## 5. Anchor/alias (biết)

```yaml
x-logging: &default-log
  driver: json-file

service:
  logging: *default-log
```

Compose hay dùng; K8s thường dùng kustomize/helm thay vì anchor phức tạp.

---

## Checklist

- [ ] Indent space, list `-`, map lồng  
- [ ] Quote khi cần  
- [ ] Đọc được file Compose mẫu  

→ [02 — YAML trong Compose/CI/K8s](../02-yaml-in-compose-ci-k8s/theory.md)
