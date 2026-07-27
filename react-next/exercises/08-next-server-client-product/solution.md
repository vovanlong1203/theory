# Đáp án gợi ý — 08 RSC + Client

```tsx
// app/products/[id]/page.tsx — NO "use client"
import { AddToCartButton } from "./add-to-cart-button";
import { getProduct } from "@/lib/products";
import { notFound } from "next/navigation";

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);
  if (!product) notFound();

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.price.toLocaleString("vi-VN")} đ</p>
      <AddToCartButton
        productId={product.id}
        name={product.name}
        price={product.price}
      />
    </div>
  );
}
```

```tsx
// add-to-cart-button.tsx
"use client";

export function AddToCartButton(props: {
  productId: string;
  name: string;
  price: number;
}) {
  function handleClick() {
    const raw = localStorage.getItem("cart");
    const cart = raw ? JSON.parse(raw) : [];
    cart.push({ ...props, qty: 1 });
    localStorage.setItem("cart", JSON.stringify(cart));
    alert("Đã thêm");
  }
  return (
    <button type="button" onClick={handleClick}>
      Thêm giỏ
    </button>
  );
}
```
