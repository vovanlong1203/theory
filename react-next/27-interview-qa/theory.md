# 27 — Câu hỏi phỏng vấn Frontend (React + Next) · Mid

Ngân hàng đầy đủ hơn: [full-question-bank.md](./full-question-bank.md)

Phỏng vấn FE mid thường tập trung:

| Cụm | Nội dung |
|-----|----------|
| 1 | React mental model, state, hooks |
| 2 | Performance & re-render |
| 3 | Next App Router / RSC |
| 4 | Forms, a11y, CSS/responsive |
| 5 | Auth, data fetching, testing |
| 6 | Whiteboard UI / debug |

---

## Cụm 1 — React

### Q1. Virtual DOM là gì? Có phải luôn nhanh hơn DOM tay?
**Đ:** Mô tả UI dạng tree → diff → update DOM tối thiểu. Không thần thánh; sai state/key vẫn chậm. Tối ưu bằng thiết kế state + đo.

### Q2. Props vs state?
**Đ:** Props từ ngoài, read-only. State nội bộ, đổi → re-render. Đổi props từ con → callback lên cha.

### Q3. Vì sao không mutate state?
**Đ:** React dựa thay đổi reference (thường); mutate tại chỗ có thể không re-render + bug khó đoán.

### Q4. Rules of Hooks?
**Đ:** Top level; chỉ trong component/custom hook; thứ tự gọi ổn định giữa các render.

### Q5. useEffect dùng khi nào? Khi nào không?
**Đ:** Side effect (fetch, subscribe, DOM imperative). Không dùng để tính derived state — tính trong render.

### Q6. Cleanup effect để làm gì?
**Đ:** Hủy subscription/timer/abort fetch — tránh leak và race setState.

### Q7. key trong list?
**Đ:** Nhận diện identity giữa renders. Dùng id ổn định; index rủi ro khi reorder/insert.

### Q8. Controlled vs uncontrolled input?
**Đ:** Controlled: value từ state. Uncontrolled: DOM/ref giữ value. Form phức tạp thường controlled.

### Q9. Lifting state up?
**Đ:** Đưa state lên cha chung gần nhất khi nhiều con cần dùng chung.

### Q10. Context dùng khi nào? Tránh khi nào?
**Đ:** Theme/auth/locale. Tránh nhét form state đổi liên tục → re-render rộng.

### Q11. useMemo / useCallback khi nào?
**Đ:** Sau khi đo re-render đắt hoặc ổn định deps cho memo child. Không default mọi chỗ.

### Q12. useRef khác useState?
**Đ:** Đổi `.current` không trigger render; giữ DOM node / timer / giá trị mutable.

---

## Cụm 2 — Next / RSC

### Q13. Server Component vs Client Component?
**Đ:** Server mặc định: async, DB, ít JS client. Client: `"use client"`, state/effect/event. Đẩy client xuống thấp (island).

### Q14. Vì sao không `"use client"` ở root layout?
**Đ:** Kéo gần như cả cây thành client → mất lợi ích RSC, bundle lớn.

### Q15. Server Actions là gì?
**Đ:** Hàm server gọi từ form/button; validate lại server; revalidatePath/tag; không tin client.

### Q16. loading.tsx làm gì?
**Đ:** UI Suspense boundary khi segment async đang chờ — streaming UX.

### Q17. Prefetch Link?
**Đ:** Next prefetch route ở production → điều hướng nhanh hơn.

### Q18. SSR vs SSG vs RSC (nói gọn)?
**Đ:** SSR HTML mỗi request; SSG/static lúc build/revalidate; RSC component chạy server, payload khác bundle client cổ điển.

---

## Cụm 3 — Data & auth

### Q19. Race condition khi fetch theo id?
**Đ:** AbortController / flag cancelled; bỏ qua response cũ.

### Q20. TanStack Query khi nào?
**Đ:** Client cache/dedupe/retry nhiều màn. List SEO/DB → ưu tiên RSC.

### Q21. Session cookie vs localStorage token?
**Đ:** HttpOnly cookie khó bị XSS đọc hơn. localStorage + JS gắn header rủi XSS.

### Q22. Ẩn nút Admin trên UI có đủ bảo mật?
**Đ:** Không. Layout/middleware + **check lại trong Server Action**.

---

## Cụm 4 — CSS / a11y

### Q23. Flex vs Grid?
**Đ:** Flex 1 chiều; Grid 2 chiều / catalog.

### Q24. Mobile-first?
**Đ:** Style mobile rồi `min-width` media nới dần.

### Q25. Vì sao cần label thật, không chỉ placeholder?
**Đ:** A11y + UX; placeholder mất khi gõ; SR cần tên control.

### Q26. focus-visible?
**Đ:** Hiện ring khi điều hướng bàn phím; tránh `outline: none` không thay thế.

---

## Cụm 5 — Test & perf

### Q27. Testing Library test thế nào?
**Đ:** Theo user (`getByRole`), không test implementation state nội bộ.

### Q28. next/image lợi ích?
**Đ:** Optimize, lazy, CLS giảm khi có size; `priority` cho LCP.

### Q29. Giảm JS bundle hướng nào?
**Đ:** RSC, island nhỏ, dynamic import lib nặng.

---

## Cụm 6 — Debug / whiteboard

### Q30. UI không cập nhật sau khi “đổi state”?
**Đ:** Kiểm tra mutate tại chỗ; setState cùng reference; key remount sai.

### Q31. Thiết kế Product list + detail Next trong 15 phút?
**Đ:** `products/page` RSC fetch; `[id]/page` RSC; `AddToCart` client; cart cookie/local; loading/not-found; index DB nếu nối backend.

### Q32. Form checkout chậm / double submit?
**Đ:** Disable pending; idempotency server; không double fetch; a11y alert lỗi.

---

## Cách trả lời mid

```text
Assumption → chọn Server/Client → data flow → edge (race/auth/a11y) → trade-off
```

Ôn thêm: [full-question-bank.md](./full-question-bank.md) · mock: [28-mid-level-prep](../28-mid-level-prep/theory.md)
