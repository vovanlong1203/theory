# Bài 01 — ProductCard

**Stack:** Vite React · **Lý thuyết:** 02 · **~45 phút**

## Yêu cầu

1. Type/data:
   ```ts
   type Product = {
     id: string;
     name: string;
     price: number; // VND
     imageUrl?: string;
   };
   ```
2. Component `ProductCard({ product })`:
   - Hiện tên, giá format `vi-VN`
   - Ảnh placeholder nếu không có `imageUrl`
3. Component `ProductGrid({ products })` render nhiều card.
4. `App` dùng mảng hardcode ≥ 3 sản phẩm.

## Không làm

- Chưa cần cart, fetch, routing.

## Acceptance

- [ ] Props one-way, không mutate `product`
- [ ] Tách `FormatPrice` (optional nhưng khuyến nghị)
- [ ] `key={product.id}` trong grid

## Đáp án

[`solution.md`](./solution.md)
