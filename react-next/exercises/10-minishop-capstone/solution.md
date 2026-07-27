# Gợi ý capstone — không phải code mẫu đầy đủ

## Cây thư mục đề xuất

```text
app/
  layout.tsx
  page.tsx
  products/
    page.tsx              # server list + searchParams
    loading.tsx
    [id]/page.tsx
    [id]/add-to-cart-button.tsx   # use client
  cart/page.tsx           # client đọc localStorage hoặc server cookie
  admin/products/
    page.tsx
    actions.ts            # use server
components/
  site-header.tsx
  product-card.tsx
lib/
  products.ts
  cart.ts
```

## Ranh giới

| File | Server/Client |
|------|----------------|
| `products/page.tsx` | Server |
| `products/[id]/page.tsx` | Server |
| `add-to-cart-button.tsx` | Client |
| `cart/page.tsx` | Client (localStorage) hoặc Server+cookie |
| `actions.ts` | Server |

## Luồng add-to-cart (hướng A)

```text
Click → client đọc localStorage → update immutably → ghi lại → optional router.refresh()
```

## Luồng checkout sau này (hướng B — nối DB)

```text
Server Action placeOrder
  → BEGIN trừ stock + insert orders/items + idempotency
  → COMMIT → revalidate → redirect
```

(Đúng bài database-design 01 / 09.)

## searchParams filter

```tsx
export default async function Page({
  searchParams,
}: {
  searchParams: Promise<{ q?: string }>;
}) {
  const { q } = await searchParams;
  const products = await listProducts(q);
  ...
}
```
