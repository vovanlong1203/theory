# Đáp án gợi ý — 09 Server Actions

```tsx
// lib/store.ts — demo memory (reset khi restart server)
export type Product = { id: string; name: string; price: number };
let products: Product[] = [];

export function listProducts() {
  return products;
}
export function addProduct(p: Product) {
  products = [...products, p];
}
export function removeProduct(id: string) {
  products = products.filter((x) => x.id !== id);
}
```

```tsx
// app/products/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { addProduct, removeProduct } from "@/lib/store";

export async function createProduct(formData: FormData) {
  const name = String(formData.get("name") ?? "").trim();
  const price = Number(formData.get("price"));
  if (!name) return { ok: false as const, error: "Tên bắt buộc" };
  if (Number.isNaN(price) || price < 0)
    return { ok: false as const, error: "Giá không hợp lệ" };

  addProduct({ id: crypto.randomUUID(), name, price });
  revalidatePath("/products");
  redirect("/products");
}

export async function deleteProduct(id: string) {
  removeProduct(id);
  revalidatePath("/products");
}
```

Form: `<form action={createProduct}>`.  
Production: thay `lib/store` bằng DB + transaction như database-design.
