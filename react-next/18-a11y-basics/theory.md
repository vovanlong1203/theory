# 18 — Accessibility (a11y) cơ bản cho mid

> A11y = người dùng bàn phím, screen reader, hoặc hạn chế thị giác vẫn dùng được UI.  
> Mid cần **form/nav/button đúng**, không cần chứng chỉ WCAG expert.

---

## 1. Nguyên tắc nhớ nhanh

1. Dùng đúng thẻ HTML (`button`, `a`, `label`, `nav`, `main`).  
2. Mọi control có **tên truy cập** (text / `aria-label` / `alt`).  
3. Điều hướng được bằng **bàn phím** (Tab, Enter, Escape).  
4. Lỗi form gắn với field (`aria-describedby` / `aria-invalid`).  
5. Đừng chỉ dựa vào màu để báo trạng thái.

---

## 2. Semantic HTML trước ARIA

```tsx
// Tốt
<button type="button" onClick={add}>Thêm giỏ</button>
<nav aria-label="Chính">...</nav>
<main>...</main>

// Xấu — div giả button thiếu keyboard/role
<div onClick={add}>Thêm giỏ</div>
```

**Rule:** nếu có thẻ HTML phù hợp → dùng thẻ đó. ARIA bổ sung khi không có.

---

## 3. Label cho input (bắt buộc)

```tsx
<label htmlFor="email">Email</label>
<input id="email" name="email" type="email" autoComplete="email" />
```

Hoặc bọc:

```tsx
<label>
  Email
  <input name="email" type="email" />
</label>
```

Placeholder **không** thay label.

---

## 4. Lỗi form accessible

```tsx
<label htmlFor="price">Giá</label>
<input
  id="price"
  name="price"
  aria-invalid={!!errors.price}
  aria-describedby={errors.price ? "price-error" : undefined}
/>
{errors.price && (
  <p id="price-error" role="alert">
    {errors.price}
  </p>
)}
```

`role="alert"` → screen reader đọc khi lỗi xuất hiện.

---

## 5. Ảnh & icon

```tsx
<img src={url} alt={product.name} />           // ảnh có nghĩa
<img src="/deco.svg" alt="" />                 // trang trí
<button type="button" aria-label="Đóng">
  <CloseIcon aria-hidden />
</button>
```

---

## 6. Focus & keyboard

- Tab đi qua đúng thứ tự (không `tabIndex` lung tung).  
- Modal: focus vào trong modal; Escape đóng; trả focus về nút mở (nâng cao — biết ý).  
- `:focus-visible` để hiện ring khi dùng bàn phím:

```css
.btn:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

Đừng `outline: none` mà không thay thế.

---

## 7. Skip link (nhẹ)

```tsx
<a href="#main" className="skip-link">
  Bỏ qua điều hướng
</a>
<main id="main">...</main>
```

---

## 8. Checklist khi review UI

- [ ] Mọi input có label  
- [ ] Nút là `<button>`, link là `<a>`/`<Link>`  
- [ ] Tab hết form/nav được  
- [ ] Lỗi có `role="alert"` hoặc gắn `aria-describedby`  
- [ ] Ảnh có `alt` hợp lý  
- [ ] Contrast đọc được (không chữ xám trên xám)

## Không cần ngay

- Audit axe toàn site chuẩn AA  
- Screen reader expert  
- ARIA cho mọi widget custom phức tạp  

→ [19 — Auth patterns Next](../19-auth-patterns-next/theory.md)
