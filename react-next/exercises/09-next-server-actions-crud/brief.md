# Bài 09 — CRUD với Server Actions

**Lý thuyết:** 12 · **~2 giờ**

## Yêu cầu

Dùng **in-memory / JSON file / SQLite** — chọn 1 (không cần Postgres ngay). Mục tiêu là flow Action đúng.

1. List products tại `/products` (server read).
2. Form `/products/new` → Server Action `createProduct(formData)`:
   - Validate name/price trên **server**
   - Persist
   - `revalidatePath("/products")` + `redirect("/products")`
3. Delete button (client hoặc form action) → `deleteProduct(id)` + revalidate.
4. `loading.tsx` khi navigate list.
5. Error validate → hiện message (trả về object `{ ok:false, error }` hoặc throw + error UI — chọn 1, ghi rõ).

## Nối DB (bonus)

Nếu đã có schema MiniShop: dùng Prisma/pg với bảng `products` — đúng constraint `price >= 0`.

## Acceptance

- [ ] `"use server"` đúng chỗ  
- [ ] Không tin validation chỉ ở client  
- [ ] List tươi sau create/delete  

## Đáp án

[`solution.md`](./solution.md)
