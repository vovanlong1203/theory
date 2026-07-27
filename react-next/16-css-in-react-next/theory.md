# 16 — CSS trong React / Next (chọn 1 hướng)

Đừng học cùng lúc 4 hệ styling. Chọn **một** để luyện MiniShop.

---

## 1. Ba hướng phổ biến

| Hướng | Ưu | Nhược | Khi chọn |
|-------|----|-------|----------|
| **CSS Modules** | Scoped, gần CSS thuần, dễ hiểu | Tự viết responsive dài hơn | Học CSS chắc tay |
| **Tailwind** | Nhanh, utility, JD hay gặp | Class dài; cần thuộc utility | Làm product nhanh |
| **Global CSS** | Đơn giản | Dễ đụng class trùng | App rất nhỏ / reset |

CSS-in-JS (styled-components…) — chỉ khi team đang dùng.

---

## 2. CSS Modules (Vite / Next)

```css
/* ProductCard.module.css */
.card {
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: 1rem;
}

.title {
  margin: 0 0 0.5rem;
  font-size: 1.125rem;
}
```

```tsx
import styles from "./ProductCard.module.css";

export function ProductCard({ name }: { name: string }) {
  return (
    <article className={styles.card}>
      <h2 className={styles.title}>{name}</h2>
    </article>
  );
}
```

Ghép class:

```tsx
className={`${styles.card} ${active ? styles.active : ""}`}
```

Next: đặt cạnh component; import `.module.css` như trên.

---

## 3. Tailwind — ý đủ dùng

```tsx
<article className="rounded-lg border border-neutral-200 p-4">
  <h2 className="text-lg font-medium">{name}</h2>
  <p className="mt-2 text-neutral-600">{price}</p>
  <button
    type="button"
    className="mt-4 rounded-md bg-emerald-800 px-3 py-2 text-white disabled:opacity-60"
  >
    Thêm giỏ
  </button>
</article>
```

Responsive:

```tsx
className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3"
```

Học theo nhu cầu: spacing scale, flex/grid utilities, `md:` `lg:`.

---

## 4. Global tokens

Dù Modules hay Tailwind, giữ **cùng ngôn ngữ khoảng cách/màu** với Figma (4/8px grid).

```css
/* app/globals.css */
:root {
  --color-accent: #0b6e4f;
}
```

---

## 5. Conditional class trong React

```tsx
function Button({ variant = "primary", children }: Props) {
  const className =
    variant === "primary" ? styles.primary : styles.secondary;
  return (
    <button type="button" className={className}>
      {children}
    </button>
  );
}
```

Thư viện `clsx` / `cn` — tiện khi class nhiều; học khi thấy string template rối.

---

## 6. Tránh

- Inline `style={{}}` cho mọi thứ (trừ giá trị động thật: width %)  
- `!important` trừ khi hết cách  
- Copy CSS khổng lồ từ theme lạ không hiểu  

---

## Khuyến nghị lộ trình bạn

```text
Bài tập 01–06, 11–12: CSS Modules (học chắc Flex/Grid)
Hoặc Tailwind nếu JD bạn apply đang ghi Tailwind
Không học cả hai song song tuần đầu
```

---

## Checklist

- [ ] Style được 1 card bằng Modules **hoặc** Tailwind  
- [ ] Không leak class global lung tung  
- [ ] Responsive class/media gắn component  

→ [17 — Figma cho developer](../17-figma-for-devs/theory.md)
