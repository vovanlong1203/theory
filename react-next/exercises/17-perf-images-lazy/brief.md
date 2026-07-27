# Bài 17 — Ảnh Next Image + lazy client

**Lý thuyết:** 21 · **~60–90 phút** · Next.js

## Yêu cầu

1. Trang `/products`: mỗi card dùng `next/image` (placeholder remote hoặc `/public`).  
2. Cấu hình `images` trong `next.config` nếu dùng remote.  
3. `sizes` hợp lý cho grid 1/2/3 cột.  
4. Hero trang chủ: `priority` cho 1 ảnh LCP.  
5. Tạo Client Component nặng giả (`HeavyReviews` sleep + list) — load bằng `next/dynamic` + fallback “Đang tải…”, chỉ hiện khi user bấm “Xem đánh giá” **hoặc** dynamic ngay với loading.  
6. Viết vào `my-answer.md`: trước/sau — bundle hoặc lý do giảm JS (1 đoạn).

## Acceptance

- [ ] Không `<img>` raw cho product list (dùng Image)  
- [ ] Có `alt`  
- [ ] Dynamic import hoạt động  

## Đáp án

[`solution.md`](./solution.md)
