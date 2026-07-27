# 17 — Figma cho developer (đọc & implement)

> Bạn không cần trở thành designer.  
> Cần **đọc file Figma** đủ để implement UI và hỏi đúng câu.

---

## 1. Dev dùng Figma để làm gì?

| Việc | Mức |
|------|-----|
| Xem frame Desktop / Mobile | Bắt buộc |
| Đo spacing, font-size, màu | Bắt buộc |
| Export icon/ảnh | Thường dùng |
| Inspect Auto Layout ≈ Flex | Rất hữu ích |
| Đọc component variants (hover, disabled) | Nên |
| Tự thiết kế design system trong Figma | **Không bắt buộc** |

---

## 2. Khái niệm cần biết

| Thuật ngữ | Ý với dev |
|-----------|-----------|
| **Frame** | “Màn hình” / artboard (Home, Product…) |
| **Auto Layout** | Giống Flex: direction, gap, padding |
| **Constraints** | Hành vi resize (trái/phải/scale) |
| **Component / Instance** | Button, Card tái sử dụng |
| **Variants** | Primary / Secondary / Disabled |
| **Styles** | Color / Text styles ≈ CSS variables |
| **Dev Mode** (nếu có) | Panel copy CSS / đo khoảng cách dễ hơn |

---

## 3. Quy trình implement từ Figma

```text
1. Xác định frame đúng (Mobile 375 / Desktop 1440)
2. Nhìn cấu trúc lớp: Header / Main / Footer
3. Với từng block: đây là Flex hàng hay Grid?
4. Ghi token: màu, font, radius, gap (4/8px)
5. Dựng HTML/JSX structure trước (chưa đẹp)
6. Gắn CSS / Tailwind
7. So DevTools vs Figma — chỉnh spacing
8. Làm bản mobile nếu có frame riêng
```

**Đừng** cố pixel-perfect 100% ngày đầu — ưu tiên hierarchy + spacing nhịp 4/8.

---

## 4. Đọc số liệu (Inspect)

Chọn layer → panel bên phải:

- Width / height  
- Font: family, weight, size, line-height  
- Fill (màu) → copy hex  
- Padding / gap nếu Auto Layout  
- Corner radius, stroke  

Map sang CSS:

| Figma | CSS |
|-------|-----|
| Auto Layout gap 16 | `gap: 1rem` |
| Padding 16 24 | `padding: 1rem 1.5rem` |
| Fill #0B6E4F | `--color-accent` / `bg-emerald-800` |
| Corner 8 | `border-radius: 8px` |
| Font 16 / Regular | `font-size: 1rem; font-weight: 400` |

---

## 5. Câu hỏi nên hỏi designer (chuyên nghiệp)

- Không có state empty/loading/error — xử lý sao?  
- Breakpoint chính thức team là gì?  
- Spacing ngoài 8pt grid có cố ý không?  
- Icon dùng SVG hay font?  
- Ảnh tỉ lệ cố định? `object-fit`?

---

## 6. Export asset

- Icon đơn giản: SVG  
- Ảnh photo: 2x PNG/WebP hoặc link CDN  
- Không export cả frame thành một ảnh nền chữ (mất a11y/SEO)

Next: để ảnh trong `public/` hoặc remote + `next/image`.

---

## 7. Không cần học sớm (Figma)

- Plugin phức tạp, prototype animation dài  
- Tự vẽ design system đầy đủ  
- Illustrator-level vector  
- Làm UI/UX research  

Nếu sau này thích product design — học riêng; đừng lẫn vào lộ trình mid DB/React.

---

## 8. Luyện không có file công ty

1. Lấy free template Figma “e-commerce” / “dashboard” (Community)  
2. Chọn **1 frame** Product list + **1** Product detail  
3. Implement bằng React/Next (bài tập 13)  
4. So lệch spacing — chỉnh  

---

## Checklist

- [ ] Mở được Figma, chuyển Desktop/Mobile  
- [ ] Đọc được gap/padding/màu/font  
- [ ] Map Auto Layout → Flex  
- [ ] Export 1 icon SVG  
- [ ] Hỏi được 2 câu khi design thiếu state  

## Xong phần UI styling khi…

Dựng được MiniShop: header + product grid responsive + card + form — từ Figma hoặc tự token — **không vỡ mobile**.

→ Bài tập: [11–13 trong exercises](../exercises/README.md)
