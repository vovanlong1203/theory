# 12 — Mutations · Route nâng cao

## 1. Server Actions — đổi dữ liệu từ UI

Server Action = hàm async chạy **trên server**, gọi từ form/button (kể cả Client Component).

```tsx
// app/products/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";

export async function createProduct(formData: FormData) {
  const name = String(formData.get("name") ?? "").trim();
  const price = Number(formData.get("price"));
  if (!name || Number.isNaN(price) || price < 0) {
    throw new Error("Invalid input");
  }
  await db.product.create({ data: { name, price } });
  revalidatePath("/products");
}
```

```tsx
// app/products/new/page.tsx — có thể là Server Component
import { createProduct } from "../actions";

export default function NewProductPage() {
  return (
    <form action={createProduct}>
      <input name="name" required />
      <input name="price" type="number" required />
      <button type="submit">Tạo</button>
    </form>
  );
}
```

`"use server"` ở file hoặc trên từng function.  
Validate **lại trên server** (không tin client).  
Gắn với DB constraints bạn học ở `database-design`.

---

## 2. Progressive enhancement & pending UI

```tsx
"use client";

import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Đang lưu…" : "Lưu"}
    </button>
  );
}
```

`useFormStatus` dùng trong **con** của `<form>`.

---

## 3. Revalidate sau mutation

| API | Việc |
|-----|------|
| `revalidatePath("/products")` | Làm mới data path |
| `revalidateTag("products")` | Làm mới fetch gắn tag |
| `redirect("/products")` | Điều hướng sau tạo thành công |

```tsx
"use server";
import { redirect } from "next/navigation";

export async function createProduct(formData: FormData) {
  // ... insert
  redirect("/products");
}
```

---

## 4. Route Handler (`route.ts`) — khi nào?

```tsx
// app/api/products/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  const products = await db.product.findMany();
  return NextResponse.json(products);
}
```

Dùng khi:

- Mobile app / bên thứ ba gọi HTTP  
- Webhook (Stripe…)  
- Không phải form HTML nội bộ  

Form nội bộ app → **Server Actions** thường gọn hơn REST tự viết.

---

## 5. Middleware (ý)

`middleware.ts` ở root: chạy trước request (auth gate, redirect locale…).  
Giữ **mỏng** — không query DB nặng trong middleware nếu có thể.

```ts
// ý tưởng
export function middleware(request: NextRequest) {
  // check cookie session → redirect /login
}
```

---

## 6. Error / not-found

```tsx
// app/products/error.tsx
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div>
      <p>Lỗi: {error.message}</p>
      <button type="button" onClick={reset}>
        Thử lại
      </button>
    </div>
  );
}
```

```tsx
import { notFound } from "next/navigation";
if (!product) notFound();
```

---

## 7. Metadata (SEO)

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Sản phẩm | MiniShop",
  description: "Danh sách sản phẩm",
};
```

Dynamic:

```tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const { id } = await params;
  const p = await getProduct(id);
  return { title: p?.name ?? "Không tìm thấy" };
}
```

---

## 8. Ảnh

```tsx
import Image from "next/image";

<Image src={product.imageUrl} alt={product.name} width={400} height={400} />
```

Giúp tối ưu size/lazy — cấu hình domain remote trong `next.config` nếu ảnh ngoài.

---

## 9. Ghép với database-design — luồng chuẩn

```text
Form (Client/Server)
  → Server Action (validate)
  → DB transaction (trừ kho / insert order + idempotency)
  → revalidatePath / redirect
  → UI list tươi
```

Đây là chỗ mid **fullstack** được trả lương: UI + đúng dữ liệu + an toàn concurrent.

---

## 10. Checklist phần B (Next)

- [ ] Server Action tạo/sửa + validate server  
- [ ] `revalidatePath` / `redirect`  
- [ ] Biết khi dùng `route.ts`  
- [ ] `error.tsx` / `not-found`  
- [ ] Metadata cơ bản  

---

## Bạn đã xong lý thuyết React + Next khi…

1. Viết được form controlled + list + fetch client có cleanup.  
2. Giải thích được Server vs Client Component.  
3. Page `async` lấy data + Client button tương tác.  
4. Server Action ghi DB + revalidate.  
5. Nối được với schema/TX đã học ở database-design.  

**Bước tiếp:** báo mình để thêm **bài tập dự án** (MiniShop UI trên Next), hoặc interview Q&A React/Next mid.
