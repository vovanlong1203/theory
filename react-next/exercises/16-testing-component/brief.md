# Bài 16 — Component test (Vitest + RTL)

**Lý thuyết:** 20 · **~90 phút**

## Yêu cầu

1. Setup Vitest + Testing Library trên Vite project (hoặc lib tách từ Next).  
2. Pure function `addToCart` (từ bài 02) — **2 unit tests**:
   - thêm SP mới  
   - cộng dồn qty  
3. Component form (bài 03 hoặc 14) — **1 test RTL**:
   - submit trống → thấy `role="alert"`, không gọi `onCreate`  
4. Chạy `npm test` pass.

## Acceptance

- [ ] Dùng `getByRole` / `getByLabelText`  
- [ ] Không snapshot vô nghĩa  

## Đáp án

[`solution.md`](./solution.md)
