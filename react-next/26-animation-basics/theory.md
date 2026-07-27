# 26 — Animation basics (mức vừa phải)

> Motion để **hierarchy / feedback**, không trang trí loạn.  
> Ưu tiên CSS; Framer Motion khi cần gesture/layout animation.

---

## 1. CSS trước

```css
.btn {
  transition: background-color 150ms ease, transform 150ms ease;
}
.btn:hover {
  transform: translateY(-1px);
}

.toast {
  animation: slide-in 200ms ease-out;
}
@keyframes slide-in {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

Dùng cho: hover nút, hiện toast, mở panel đơn giản.

---

## 2. `prefers-reduced-motion`

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation: none !important;
    transition: none !important;
  }
}
```

A11y — bắt buộc biết.

---

## 3. Framer Motion — khi nào

```tsx
import { motion, AnimatePresence } from "framer-motion";

<AnimatePresence>
  {open && (
    <motion.div
      initial={{ opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: 8 }}
    >
      Toast
    </motion.div>
  )}
</AnimatePresence>
```

Hợp: mount/unmount, shared layout, drag.  
Không hợp: animate mọi div “cho sang”.

---

## 4. Nguyên tắc product

| Nên | Không |
|-----|-------|
| 150–250ms feedback | Animation > 1s chặn thao tác |
| Một chỗ nhấn mạnh / trang | 10 chỗ bounce cùng lúc |
| Tôn trọng reduced-motion | Bỏ outline để animation đẹp |

---

## 5. Checklist

- [ ] Viết được transition + keyframes toast  
- [ ] Có reduced-motion  
- [ ] Biết khi kéo Framer Motion  

→ [27 — Interview Q&A](../27-interview-qa/theory.md)
