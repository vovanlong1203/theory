# 23 — i18n (đa ngôn ngữ) cơ bản

> Mục tiêu mid: biết **tách chữ khỏi UI**, đổi locale, format số/ngày — không build TMS doanh nghiệp.

---

## 1. Vì sao cần i18n?

Hardcode `"Thêm giỏ"` → khó Anh/Nhật, khó A/B copy.  
i18n = dictionary theo locale (`vi`, `en`, `ja`) + API `t("cart.add")`.

---

## 2. Thành phần

| Mảnh | Việc |
|------|------|
| **Locale** | `vi-VN`, `en-US` |
| **Messages** | JSON/YAML key → string |
| **t(key)** | Lấy chuỗi + thay biến |
| **Format** | `Intl.NumberFormat`, `Intl.DateTimeFormat` |
| **Routing** (Next) | `/en/products`, `/vi/products` hoặc cookie locale |

---

## 3. Ví dụ dictionary

```json
// messages/vi.json
{
  "cart.add": "Thêm giỏ",
  "cart.items": "{count} sản phẩm",
  "price": "{value} đ"
}
```

```json
// messages/en.json
{
  "cart.add": "Add to cart",
  "cart.items": "{count} items",
  "price": "{value}"
}
```

```ts
function t(dict: Record<string, string>, key: string, vars?: Record<string, string | number>) {
  let s = dict[key] ?? key;
  if (vars) {
    for (const [k, v] of Object.entries(vars)) {
      s = s.replace(`{${k}}`, String(v));
    }
  }
  return s;
}
```

Production: `next-intl`, `next-i18next`, hoặc App Router `[locale]` segment.

---

## 4. Format tiền / ngày (quan trọng hơn dịch máy)

```ts
new Intl.NumberFormat("vi-VN", { style: "currency", currency: "VND" }).format(199000);
new Intl.DateTimeFormat("ja-JP", { dateStyle: "medium" }).format(new Date());
```

Giá/ngày **không** nối string tay nếu app đa vùng.

---

## 5. Next App Router — pattern phổ biến

```text
app/
  [locale]/
    layout.tsx   # load messages
    page.tsx
```

- `middleware` detect `Accept-Language` hoặc cookie → rewrite locale  
- Tránh flash sai ngôn ngữ  

---

## 6. Checklist / không cần sớm

**Nên:** tách string, `Intl`, biết lib next-intl.  
**Chưa:** translation CI, ICU phức tạp, RTL đầy đủ (trừ JD Ả Rập/Hebrew).

→ [24 — PWA](../24-pwa-basics/theory.md)
