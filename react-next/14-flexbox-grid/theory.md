# 14 — Flexbox & Grid

Hai công cụ layout chính. Nắm vững = làm được hầu hết UI app.

---

## 1. Flexbox — hàng / cột một chiều

```css
.row {
  display: flex;
  flex-direction: row;      /* mặc định */
  align-items: center;      /* trục cross */
  justify-content: space-between; /* trục main */
  gap: 1rem;                /* khoảng cách — ưu tiên hơn margin thủ công */
}
```

| Thuộc tính | Việc |
|------------|------|
| `justify-content` | Phân bố theo chiều chính |
| `align-items` | Căn theo chiều phụ |
| `flex-wrap: wrap` | Xuống hàng khi hẹp |
| `flex: 1` | Con co giãn chiếm phần còn lại |
| `gap` | Khoảng cách giữa các con |

### Ví dụ — header MiniShop

```css
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--color-border);
}

.header nav {
  display: flex;
  gap: 1rem;
}
```

### Ví dụ — card: ảnh + nội dung ngang

```css
.product-row {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.product-row img {
  width: 96px;
  height: 96px;
  object-fit: cover;
  flex-shrink: 0;
}

.product-row .body {
  flex: 1;
  min-width: 0; /* cho text truncate hoạt động trong flex */
}
```

---

## 2. Grid — lưới 2 chiều

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.25rem;
}
```

Responsive (chi tiết ch.15):

```css
.product-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 640px) {
  .product-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .product-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

Hoặc `auto-fill`:

```css
grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
```

---

## 3. Khi nào Flex vs Grid?

| Nhu cầu | Chọn |
|---------|------|
| Nav, toolbar, hàng nút, căn giữa 1 chiều | **Flex** |
| Catalog nhiều card đều cột | **Grid** |
| Page: sidebar + main | Grid hoặc Flex đều được |
| Form label–input từng hàng | Flex / Grid 2 cột |

Thường: **page bằng Grid/Flex lớn**, bên trong card dùng Flex.

---

## 4. Căn giữa trang (classic)

```css
.center {
  display: flex;
  min-height: 100vh;
  align-items: center;
  justify-content: center;
}
```

---

## 5. Lỗi hay gặp

| Lỗi | Fix |
|-----|-----|
| Text tràn flex item | `min-width: 0` trên child |
| Ảnh làm vỡ layout | `max-width: 100%` + `object-fit` |
| Dùng margin thay gap lung tung | `gap` trên container |
| Grid cột cố định trên mobile | đổi `grid-template-columns` trong media |

---

## Checklist

- [ ] Header flex space-between  
- [ ] Product grid 1→2→3 cột  
- [ ] Biết `gap`, `flex: 1`, `minmax`  
- [ ] Phân biệt flex vs grid  

→ [15 — Responsive](../15-responsive/theory.md)
