# 09 — App Router

## 1. File = Route

Trong `app/`, thư mục quyết định URL:

| File | URL |
|------|-----|
| `app/page.tsx` | `/` |
| `app/products/page.tsx` | `/products` |
| `app/products/[id]/page.tsx` | `/products/123` |
| `app/about/page.tsx` | `/about` |

`page.tsx` = UI của segment đó.  
`layout.tsx` = khung bọc các page con (giữ state UI khi điều hướng trong cùng layout — theo thiết kế Next).

---

## 2. Layout lồng nhau

```text
app/
  layout.tsx                 # root (html/body)
  page.tsx                   # /
  products/
    layout.tsx               # thêm sidebar products
    page.tsx                 # /products
    [id]/page.tsx           # /products/:id
```

```tsx
// app/products/layout.tsx
export default function ProductsLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="products-shell">
      <aside>Danh mục</aside>
      <div>{children}</div>
    </div>
  );
}
```

---

## 3. Dynamic segment + `params`

```tsx
// app/products/[id]/page.tsx
type Props = { params: Promise<{ id: string }> }; // Next 15: params async

export default async function ProductPage({ params }: Props) {
  const { id } = await params;
  return <h1>Sản phẩm {id}</h1>;
}
```

> Phiên bản Next có thể khác sync/async `params` — đọc type dự án bạn; ý chính: lấy `id` từ URL.

Search params:

```tsx
// /products?q=ao
type Props = { searchParams: Promise<{ q?: string }> };

export default async function Page({ searchParams }: Props) {
  const { q } = await searchParams;
  return <p>Tìm: {q ?? "—"}</p>;
}
```

---

## 4. Điều hướng

### `<Link>` — ưu tiên

```tsx
import Link from "next/link";

<Link href="/products">Danh sách</Link>
<Link href={`/products/${id}`}>Chi tiết</Link>
```

Prefetch mặc định (production) → điều hướng nhanh.

### Programmatic

```tsx
"use client";
import { useRouter } from "next/navigation";

const router = useRouter();
router.push("/cart");
router.replace("/login");
router.back();
```

`useRouter` / `usePathname` / `useSearchParams` → **Client Component**.

---

## 5. Special files (biết tên)

| File | Việc |
|------|------|
| `page.tsx` | UI route |
| `layout.tsx` | UI chung |
| `loading.tsx` | UI đang tải (Suspense boundary) |
| `error.tsx` | Error UI (client) |
| `not-found.tsx` | 404 |
| `route.ts` | HTTP handler (API) |
| `template.tsx` | Giống layout nhưng remount mỗi navigate |

---

## 6. Route Groups & tổ chức

```text
app/
  (marketing)/page.tsx      # URL vẫn /
  (shop)/products/page.tsx  # /products
```

`(marketing)` **không** thành segment URL — chỉ nhóm layout/file.

---

## 7. Ví dụ MiniShop routes

```text
app/
  layout.tsx
  page.tsx                    # home
  products/page.tsx           # list
  products/[id]/page.tsx     # detail
  cart/page.tsx
  api/health/route.ts         # optional GET health
```

---

## Checklist

- [ ] Map thư mục → URL  
- [ ] Dynamic `[id]` + Link  
- [ ] Biết layout vs page  
- [ ] `useRouter` chỉ ở client  

→ [10 — Server vs Client Components](../10-server-client-components/theory.md)
