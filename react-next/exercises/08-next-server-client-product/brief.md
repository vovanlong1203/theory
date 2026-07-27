# Bài 08 — Server page + Client island

**Lý thuyết:** 10–11 · **~75 phút**

## Yêu cầu

1. `app/products/[id]/page.tsx` = **Server Component**:
   - Lấy product (module data hoặc `fetch` fake).
   - Render tên, giá, mô tả.
2. `AddToCartButton.tsx` = **`"use client"`**:
   - Nhận `productId`, `name`, `price` (serializable).
   - Click → lưu vào `localStorage` key `cart` (đọc-ghi JSON) hoặc state + log.
3. **Không** đặt `"use client"` trên `page.tsx`.
4. Optional: `Suspense` + async child chậm giả lập streaming.

## Cấm

- Import DB/fake chỉ-server vào file client.
- `useEffect` fetch trên page trong khi có thể async server.

## Acceptance

- [ ] View source / bundle mindset: page server, button client  
- [ ] Props truyền đúng kiểu đơn giản  
- [ ] Click hoạt động  

## Đáp án

[`solution.md`](./solution.md)
