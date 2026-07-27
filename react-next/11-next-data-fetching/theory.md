# 11 — Data fetching trong Next.js (App Router)

## 1. Fetch trên Server Component (cách chính)

```tsx
async function getProducts() {
  const res = await fetch("https://api.example.com/products", {
    next: { revalidate: 60 }, // ISR-like: cache 60s
  });
  if (!res.ok) throw new Error("Failed");
  return res.json();
}

export default async function ProductsPage() {
  const products = await getProducts();
  return (
    <ul>
      {products.map((p: { id: string; name: string }) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

Hoặc gọi DB trực tiếp (không lộ connection string ra client):

```tsx
import { db } from "@/lib/db";

export default async function Page() {
  const products = await db.product.findMany();
  return ...;
}
```

---

## 2. Cache / độ tươi — mindset

Hành vi cache của `fetch` trong Next thay đổi theo version — **đọc docs version bạn dùng**. Ý cần nắm:

| Nhu cầu | Hướng |
|---------|--------|
| Trang marketing đổi ít | Static / revalidate dài |
| Giá / tồn kho | `revalidate` ngắn hoặc dynamic mỗi request |
| Data theo user đăng nhập | Không cache chung nhầm user |

```ts
fetch(url, { cache: "no-store" }); // luôn tươi (dynamic)
fetch(url, { next: { revalidate: 3600 } });
fetch(url, { next: { tags: ["products"] } }); // gắn tag để revalidateTag sau mutation
```

---

## 3. `loading.tsx` + Streaming

```tsx
// app/products/loading.tsx
export default function Loading() {
  return <p>Đang tải sản phẩm…</p>;
}
```

Khi page `async` chậm, Next hiện `loading` nhờ Suspense boundary tự tạo cho segment.

Tự chia:

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <h1>Shop</h1>
      <Suspense fallback={<p>Đang tải list…</p>}>
        <ProductList /> {/* async server child */}
      </Suspense>
    </>
  );
}
```

→ First paint nhanh hơn (streaming).

---

## 4. Parallel vs waterfall

```tsx
// Waterfall — chậm
const user = await getUser();
const orders = await getOrders(user.id);

// Song song khi độc lập
const [cats, promos] = await Promise.all([getCategories(), getPromos()]);
```

Design fetch: độc lập → `Promise.all`.

---

## 5. Client fetch — khi nào còn dùng?

- Data phụ thuộc tương tác liên tục (typeahead)  
- Subscription / realtime  
- Phần widget chỉ client  

Vẫn dùng pattern ch.06 (abort/race).  
Hoặc Server Action + `useFormStatus` / router refresh sau mutation (ch.12).

---

## 6. Ví dụ MiniShop — list + detail

```tsx
// app/products/page.tsx
export default async function Page() {
  const products = await db.product.findMany({
    where: { deletedAt: null },
    orderBy: { name: "asc" },
  });
  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>
          <a href={`/products/${p.id}`}>{p.name}</a>
        </li>
      ))}
    </ul>
  );
}
```

```tsx
// app/products/[id]/page.tsx
import { notFound } from "next/navigation";

export default async function Page({ params }) {
  const { id } = await params;
  const product = await db.product.findUnique({ where: { id } });
  if (!product) notFound();
  return <h1>{product.name}</h1>;
}
```

Nối với **database-design**: query đúng index `(deleted_at)`, PK lookup.

---

## 7. Lỗi & empty

- Throw → `error.tsx`  
- Không có record → `notFound()`  
- Empty list → UI “Chưa có sản phẩm” trong page  

---

## Checklist

- [ ] Fetch/DB trên Server Component  
- [ ] Biết `revalidate` / `no-store` mindset  
- [ ] `loading.tsx` / Suspense  
- [ ] Tránh waterfall không cần thiết  

→ [12 — Mutations · Route nâng cao](../12-next-mutations-routing-advanced/theory.md)
