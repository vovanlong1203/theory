# Đáp án gợi ý — 07 Routes

```tsx
// app/layout.tsx — nav
<nav>
  <Link href="/">Home</Link>
  <Link href="/products">Products</Link>
  <Link href="/cart">Cart</Link>
</nav>

// app/products/[id]/page.tsx
import { notFound } from "next/navigation";
import { PRODUCTS } from "@/lib/products";

export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = PRODUCTS.find((p) => p.id === id);
  if (!product) notFound();
  return <h1>{product.name}</h1>;
}
```

`loading.tsx`: `export default function Loading() { return <p>Đang tải…</p>; }`
