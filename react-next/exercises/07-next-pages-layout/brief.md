# Bài 07 — Next.js routes + layout

**Stack:** `create-next-app` App Router · **Lý thuyết:** 08–09 · **~60 phút**

## Yêu cầu

Tạo routes:

| URL | Nội dung |
|-----|----------|
| `/` | Home chào MiniShop + link tới products |
| `/products` | List hardcode (Server Component OK) |
| `/products/[id]` | Detail theo `params.id` (fake data map) |
| `/cart` | Trang giỏ placeholder |

1. `app/layout.tsx`: nav dùng `next/link` (Home, Products, Cart).
2. `app/products/layout.tsx`: thêm tiêu đề “Catalog” bọc children.
3. Dynamic page: id không có trong map → `notFound()`.
4. Thêm `app/products/loading.tsx` (skeleton text đơn giản).

## Acceptance

- [ ] Điều hướng không full reload (Link)  
- [ ] Layout products chỉ bọc nhánh products  
- [ ] 404 khi id sai  

## Đáp án

[`solution.md`](./solution.md)
