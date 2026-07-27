# 15 — Responsive (mobile-first)

Responsive = UI **dùng được** trên điện thoại → tablet → desktop. Mid cần “không vỡ”, không cần mọi animation mượt.

---

## 1. Mobile-first

Viết style cho màn hẹp trước, rồi **nới** bằng `min-width`:

```css
.container {
  width: min(100% - 2rem, 1100px);
  margin-inline: auto;
}

.product-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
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

Breakpoint gợi ý (không thánh): `640` / `768` / `1024` / `1280`.  
Team dùng Tailwind: `sm` `md` `lg` — cùng ý.

---

## 2. Viewport meta (HTML)

Next/Vite template thường đã có:

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

Thiếu cái này → “responsive” trên điện thoại sẽ sai.

---

## 3. Pattern hay dùng

### Stack trên mobile, hàng trên desktop

```css
.toolbar {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

@media (min-width: 768px) {
  .toolbar {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
}
```

### Nav

- Mobile: menu đơn giản / hamburger (JS toggle — Client Component)  
- Desktop: link ngang  

MVP học: **luôn hiện link**, wrap bằng `flex-wrap` — chưa bắt buộc hamburger ngay.

### Ảnh

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

Next: `<Image>` + `sizes` khi làm production.

### Chữ & nút chạm

- Nút/touch ≥ ~44px chiều cao dễ bấm  
- Không font quá nhỏ trên mobile (`1rem` body ổn)

---

## 4. Kiểm tra bằng DevTools

1. Chrome/Firefox → Toggle device toolbar  
2. Thử 375 / 768 / 1280  
3. Xem overflow ngang (`Ctrl/Cmd + Shift + C` kiểm tra element tràn)  

Overflow ngang = thường có width cố định / flex child không `min-width: 0`.

---

## 5. Container query (biết tên)

Hiện đại: component responsive theo **kích thước container**, không chỉ viewport.  
Học sau khi vững media `min-width`. Tra khi team dùng.

---

## 6. Tiêu chí “đủ tốt” cho mid

- [ ] 375px: đọc được, bấm được, không scroll ngang  
- [ ] 768px+: grid ≥ 2 cột hợp lý  
- [ ] Form input full width trên mobile  
- [ ] Không che nội dung bởi nav cứng  

Pixel-perfect mọi device = bonus, không phải gate mid fullstack.

---

## Checklist

- [ ] Viết mobile-first + 2 breakpoint  
- [ ] `width: min(100% - …, max)` container  
- [ ] Biết check DevTools  
- [ ] Ảnh không tràn  

→ [16 — CSS trong React/Next](../16-css-in-react-next/theory.md)
