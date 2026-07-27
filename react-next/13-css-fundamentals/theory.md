# 13 — CSS fundamentals (mức dev implement)

> Mục tiêu: dựng UI **đọc được, không vỡ**, khớp design vừa đủ — không thành CSS artist.

---

## 1. Box model

Mỗi element = content + padding + border + margin.

```css
.card {
  box-sizing: border-box; /* width gồm padding + border — hầu như luôn bật */
  width: 320px;
  padding: 16px;
  border: 1px solid #ddd;
  margin-bottom: 12px;
}
```

Nên global:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

---

## 2. Đơn vị hay dùng

| Đơn vị | Khi dùng |
|--------|----------|
| `rem` | font-size, spacing theo root (responsive/a11y tốt) |
| `px` | border, shadow nhỏ, giá trị cố định thiết kế đưa |
| `%` | width theo cha |
| `vw` / `vh` | full viewport — cẩn thận mobile |
| `em` | theo font-size element hiện tại — dễ rối nếu lồng |

Mid thực tế: spacing/font dùng **rem** (hoặc scale Tailwind), border hay **px**.

---

## 3. Display & flow cơ bản

```css
.hidden { display: none; }      /* không chiếm chỗ */
.invisible { visibility: hidden; } /* vẫn chiếm chỗ */
.block { display: block; }
.inline-block { display: inline-block; }
```

Layout hiện đại: **Flexbox + Grid** (ch.14) — ít dùng float.

---

## 4. Typography & màu tối thiểu

```css
:root {
  --color-text: #1a1a1a;
  --color-muted: #5c5c5c;
  --color-bg: #ffffff;
  --color-border: #e5e5e5;
  --color-accent: #0b6e4f;
  --font-sans: system-ui, sans-serif;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --radius: 8px;
}

body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--color-text);
  line-height: 1.5;
}

h1, h2, h3 { line-height: 1.2; }
```

CSS variables = “design token” nhẹ — dễ khớp Figma sau.

---

## 5. Ví dụ — nút + card tối giản

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.5rem 1rem;
  border: none;
  border-radius: var(--radius);
  background: var(--color-accent);
  color: white;
  cursor: pointer;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.card {
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  padding: var(--space-4);
  background: var(--color-bg);
}
```

Trong JSX: `className="btn"`, `className="card"`.

---

## 6. Reset / normalize mindset

Browser default lệch nhau. Tối thiểu:

- `box-sizing: border-box`
- `body { margin: 0 }`
- ảnh `max-width: 100%; height: auto`

Không cần thuộc toàn bộ CSS reset dài.

---

## Checklist

- [ ] Hiểu box model + `border-box`  
- [ ] Dùng được rem/px có chủ đích  
- [ ] Có vài CSS variables cơ bản  
- [ ] Style được button + card  

→ [14 — Flexbox & Grid](../14-flexbox-grid/theory.md)
