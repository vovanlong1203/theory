# Bài 05 — Fetch chi tiết + chống race

**Lý thuyết:** 06 · **~75 phút**

## Yêu cầu

1. Fake API: có thể dùng [JSONPlaceholder](https://jsonplaceholder.typicode.com/posts/:id) hoặc mock `delay` + data local.
2. UI: nhập `id` (hoặc nút prev/next id) → load detail.
3. States: `loading` | `error` | `data`.
4. **Bắt buộc** xử lý race:
   - Đổi id nhanh → response cũ không được `setState` đè mới.
   - Dùng `cancelled` flag **hoặc** `AbortController`.
5. Unmount giữa chừng không warning / không setState sai.

## Acceptance

- [ ] Đổi id liên tục vẫn đúng data cuối  
- [ ] Hiện loading khi fetch  
- [ ] Error UI khi fail  

## Đáp án

[`solution.md`](./solution.md)
