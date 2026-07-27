# 01 — Docker fundamentals

## 1. Docker giải quyết gì?

“Chạy được trên máy tôi” vs “không chạy trên server” → khác OS, version Node, thư viện hệ thống.

**Docker** đóng gói app + runtime + dependency thành **image**, chạy thành **container** gần như giống nhau trên mọi máy có Docker.

```text
Code +Deps +Config  →  Image (template)  →  Container (process đang chạy)
```

---

## 2. Container vs Virtual Machine

| | Container | VM |
|--|-----------|-----|
| Ảo hóa | Process + filesystem (chia kernel host) | Máy ảo cả OS |
| Khởi động | Nhanh (giây) | Chậm hơn |
| Nặng | Nhẹ hơn | Nặng hơn |
| Cách ly | Mạnh vừa (process-level) | Mạnh hơn (hardware-ish) |

Container **không** thay VM mọi chỗ; thường chạy trên VM/cloud host.

---

## 3. Docker Engine (đủ biết)

- **Daemon** (`dockerd`): quản lý image/container  
- **CLI** (`docker`): bạn gõ lệnh  
- **Registry**: nơi lưu image (Docker Hub, GHCR…)

---

## 4. Cài đặt

- macOS/Windows: **Docker Desktop**  
- Linux: Docker Engine + Compose plugin  

Kiểm tra:

```bash
docker version
docker compose version
docker run hello-world
```

---

## 5. Use case mid fullstack

| Việc | Docker giúp |
|------|-------------|
| Postgres/MySQL local | Không cài bẩn máy |
| Redis, Mailhog | Phụ thuộc một lệnh |
| Giống staging | Cùng Dockerfile |
| Onboard member mới | `compose up` |

---

## Checklist

- [ ] Phân biệt image vs container  
- [ ] Biết container ≠ VM đầy đủ  
- [ ] `hello-world` chạy được  

→ [02 — Images & containers](../02-images-containers/theory.md)
