# Bài 14 — Login form accessible

**Lý thuyết:** 18 · **~60 phút** · [HOC-TU-CODE](../../../HOC-TU-CODE.md)

## Yêu cầu

Form login (Vite hoặc Next client):

1. `email` + `password` có `<label htmlFor>` đúng.  
2. Submit: nếu trống → `role="alert"` mô tả lỗi; `aria-invalid` trên field.  
3. Nút là `<button type="submit">`.  
4. Có `:focus-visible` style (CSS).  
5. Tab qua được toàn bộ control.  
6. Icon-only (nếu có hiện/ẩn password) phải `aria-label`.

## Cấm

- Chỉ dùng placeholder làm label.  
- `<div onClick>` giả button.

## Acceptance

- [ ] Keyboard only hoàn thành được form  
- [ ] Screen-reader mindset: lỗi có tên  

## Đáp án

[`solution.md`](./solution.md)
