# Bài 10 — Capstone MiniShop (Next.js)

**Độ khó:** ★★★★ · **Thời gian:** 1–2 ngày · **Lý thuyết:** 01–12 + DB nếu nối

## Mục tiêu

App MiniShop nhỏ **dùng được**, cấu trúc giống production junior–mid:

```text
/                 Home
/products         List + filter (searchParams ?q=)
/products/[id]    Detail + Add to cart (client island)
/cart             Xem giỏ (localStorage hoặc cookie/server — chọn 1)
/admin/products   (optional) CRUD Server Actions
```

## Bắt buộc

1. App Router + root layout nav.  
2. Product detail: **Server Component** fetch/data + **Client** add-to-cart.  
3. Cart: thêm / đổi qty / xóa / tổng tiền.  
4. Empty + loading + not-found.  
5. Tách `components/`, `lib/`.  
6. Đọc `NOTES`: không `"use client"` root layout trừ khi thật cần.

## Chọn 1 hướng data

| Hướng | Phù hợp |
|-------|---------|
| **A. Fake** | Mảng + localStorage cart — xong UI nhanh |
| **B. DB** | Postgres/MySQL + schema MiniShop (`database-design`) + Server Actions |

## Deliverables

File `my-capstone.md`:

1. Quyết định A hay B + vì sao  
2. Cây thư mục `app/`  
3. Chỗ nào Server / Client  
4. Luồng add-to-cart (sequence ngắn)  
5. (Nếu B) bảng DB dùng + chỗ transaction  
6. Link repo / screenshot  

## Checklist tự review

- [ ] Không fetch waterfall vô ích  
- [ ] Validate server nếu có mutation  
- [ ] key/list/immutability đúng  
- [ ] Mobile nav đọc được (CSS tối thiểu OK)  

## Rubric / 20

Giống mid: chức năng 6 · RSC boundary 4 · state/cart 4 · UX states 3 · cấu trúc 3.

## Gợi ý cấu trúc

[`solution.md`](./solution.md)
