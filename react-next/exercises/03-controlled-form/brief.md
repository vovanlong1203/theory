# Bài 03 — Form thêm sản phẩm (controlled)

**Lý thuyết:** 05 · **~60 phút**

## Yêu cầu

1. Form controlled: `name`, `price` (string input OK).
2. Validate:
   - name không rỗng (trim)
   - price là số ≥ 0
3. Hiện lỗi dưới field / banner.
4. Submit thành công → gọi `onCreate(product)` (cha thêm vào list state) → reset form.
5. Disable nút submit khi đang “saving” (giả lập `await delay(500)`).

## Acceptance

- [ ] Không reload trang  
- [ ] Lỗi rõ ràng  
- [ ] Reset sau success  

## Đáp án

[`solution.md`](./solution.md)
