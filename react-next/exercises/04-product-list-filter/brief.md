# Bài 04 — List + filter + sort

**Lý thuyết:** 05 · **~60–75 phút**

## Yêu cầu

1. State `products` (hardcode hoặc từ bài 03).
2. Controlled input `query` — lọc theo tên (không phân biệt hoa thường).
3. Select sort: `price-asc` | `price-desc` | `name`.
4. **Derived data:** `filtered` tính trong render (không `useEffect` sync list).
5. Empty state: “Không có sản phẩm phù hợp”.
6. `key={id}` đúng.

## Cấm

- `useEffect` để set `filtered` từ `products + query` (anti-pattern).

## Đáp án

[`solution.md`](./solution.md)
