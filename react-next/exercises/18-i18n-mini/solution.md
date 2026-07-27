# Đáp án gợi ý — 18

```ts
import vi from "./messages/vi.json";
import en from "./messages/en.json";

const dicts = { vi, en };

export function t(
  locale: "vi" | "en",
  key: string,
  vars?: Record<string, string | number>
) {
  let s = (dicts[locale] as Record<string, string>)[key] ?? key;
  if (vars) {
    for (const [k, v] of Object.entries(vars)) {
      s = s.replaceAll(`{${k}}`, String(v));
    }
  }
  return s;
}

export function formatMoney(locale: "vi" | "en", value: number) {
  if (locale === "vi") {
    return new Intl.NumberFormat("vi-VN", {
      style: "currency",
      currency: "VND",
    }).format(value);
  }
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
  }).format(value / 25000); // demo convert — hoặc giữ USD list riêng
}
```

UI: `t(locale, "cart.items", { count: 3 })`.
