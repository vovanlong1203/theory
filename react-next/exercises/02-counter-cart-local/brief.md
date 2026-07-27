# Bài 02 — Qty + giỏ hàng local

**Lý thuyết:** 03 · **~60 phút**

## Yêu cầu

1. Mỗi `ProductCard` có `qty` local (useState, min 1) + nút “Thêm giỏ”.
2. `App` giữ `cart: { productId, name, price, qty }[]`.
3. Khi thêm:
   - Nếu SP đã có trong giỏ → **cộng dồn qty** (immutability).
   - Chưa có → push item mới.
4. Hiện `CartSummary`: tổng số món + tổng tiền.
5. Nút xóa 1 dòng giỏ.

## Ràng buộc

- Không mutate array/object state trực tiếp (`push` trên state cũ).
- Dùng functional update khi cần.

## Acceptance

- [ ] Thêm 2 lần cùng SP → 1 dòng, qty đúng  
- [ ] Tổng tiền = Σ price * qty  
- [ ] Xóa hoạt động  

## Đáp án

[`solution.md`](./solution.md)
