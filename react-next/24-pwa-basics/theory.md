# 24 — PWA basics (vừa đủ)

> PWA = web app có thể **cài được / offline nhẹ / icon**.  
> Mid biết khái niệm + khi nào bật; đừng biến mọi site thành PWA.

---

## 1. Ba trụ

| Trụ | Ý |
|-----|---|
| **HTTPS** | Bắt buộc cho service worker |
| **Web App Manifest** | Tên, icon, `display`, theme color |
| **Service Worker** | Cache asset / offline fallback |

---

## 2. Manifest tối thiểu

```json
{
  "name": "MiniShop",
  "short_name": "MiniShop",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0b6e4f",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

Next: đặt `public/manifest.webmanifest` + metadata link.

---

## 3. Service worker mindset

```text
Install → cache shell (HTML/CSS/JS quan trọng)
Fetch  → cache-first (static) hoặc network-first (API)
```

Lib: `serwist` / Workbox / `@ducanh2912/next-pwa` (ecosystem đổi — đọc docs thời điểm dùng).

**Cẩn thận:** cache API user-specific sai → lộ data. API auth thường **network-only**.

---

## 4. Khi nào nên / không

| Nên cân nhắc | Không bắt buộc |
|--------------|----------------|
| Tool nội bộ mobile-like | Marketing site SEO thuần |
| Offline đọc catalog nhẹ | Checkout tiền — luôn online + server |
| Add to Home Screen | Ép PWA khi không có nhu cầu |

---

## 5. Checklist mid

- [ ] Biết manifest fields chính  
- [ ] Biết SW cache static ≠ cache private API  
- [ ] Không hứa “offline checkout” nếu chưa thiết kế sync  

→ [25 — Design system components](../25-design-system-components/theory.md)
