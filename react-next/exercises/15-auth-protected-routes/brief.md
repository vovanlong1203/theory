# Bài 15 — Protected routes (session giả lập)

**Lý thuyết:** 19 · **~2 giờ** · Next App Router

## Yêu cầu (không cần OAuth thật)

Giả lập auth bằng **cookie** + memory/Map hoặc file JSON:

1. `/login` — form → Server Action `login(formData)`:
   - Nếu `email === "admin@test.com"` && `password === "password"` → set cookie `session=admin` (httpOnly nếu làm được trong Action).
   - Sai → trả lỗi.
2. `/admin` — `layout.tsx` Server: đọc session; không có → `redirect("/login")`.
3. Server Action `createProduct` (hoặc `logout`) **phải** check session lại.
4. Header: hiện “Admin” chỉ khi có session (có thể truyền từ server layout).  
5. `logout` xóa cookie + redirect.

## Acceptance

- [ ] Vào `/admin` chưa login → login  
- [ ] Gọi Action khi đã xóa cookie → unauthorized  
- [ ] UI ẩn link ≠ bỏ check server  

## Đáp án

[`solution.md`](./solution.md)
