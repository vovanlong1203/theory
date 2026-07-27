# 10 — Server Components vs Client Components

Đây là **khái niệm quan trọng nhất** khi học Next App Router. Hiểu ranh giới = thiết kế được app; không hiểu = nhồi `"use client"` lung tung.

---

## 1. Mặc định trong `app/`: Server Component

```tsx
// Không có "use client" → Server Component
export default async function ProductPage() {
  const product = await db.product.findFirst(); // OK trên server
  return <h1>{product.name}</h1>;
}
```

Server Component có thể:

- `async`  
- Đọc DB / secrets / file server  
- Import module nặng chỉ chạy server  

**Không** có: `useState`, `useEffect`, `onClick` trực tiếp, API chỉ có trên browser.

---

## 2. Client Component — `"use client"`

Đặt **dòng đầu file**:

```tsx
"use client";

import { useState } from "react";

export function QuantityPicker() {
  const [qty, setQty] = useState(1);
  return (
    <button type="button" onClick={() => setQty((q) => q + 1)}>
      {qty}
    </button>
  );
}
```

Cần khi: state, effect, event browser, hooks chỉ client (`useRouter` từ `next/navigation` cho interactive nav…).

---

## 3. Thành phần ghép — pattern chuẩn

```text
Server Page (fetch data)
  └── Client island (nút, form, qty)
```

```tsx
// app/products/[id]/page.tsx  — Server
import { AddToCartButton } from "./add-to-cart-button";

export default async function Page({ params }) {
  const { id } = await params;
  const product = await getProduct(id);
  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.price}</p>
      <AddToCartButton productId={product.id} />
    </div>
  );
}
```

```tsx
// add-to-cart-button.tsx
"use client";

export function AddToCartButton({ productId }: { productId: string }) {
  return (
    <button type="button" onClick={() => console.log("add", productId)}>
      Thêm giỏ
    </button>
  );
}
```

**Đẩy `"use client"` xuống thấp nhất có thể** — tree trên vẫn server → ít JS gửi client.

---

## 4. Truyền props Server → Client

Được: JSON-serializable (string, number, plain object, array…).

```tsx
<AddToCartButton productId={product.id} name={product.name} />
```

**Không** truyền: hàm tùy ý (trừ Server Actions), class instance, Date không serialize cẩn thận…  

Client **không** import server-only module (DB client) trực tiếp.

---

## 5. Children composition vượt ranh giới

```tsx
// Server
import { ClientModal } from "./client-modal";

export default function Page() {
  return (
    <ClientModal>
      {/* children này có thể là Server Component */}
      <ExpensiveServerTable />
    </ClientModal>
  );
}
```

Pattern mạnh: Client wrapper + Server children — hiểu dần khi làm layout modal/tabs.

---

## 6. Quyết định nhanh

| Cần… | Chọn |
|------|------|
| Fetch DB, secrets | Server |
| SEO content chính | Server |
| onClick, useState, form interactive | Client |
| Chart thư viện chỉ browser | Client |
| Đọc `localStorage` | Client (+ effect) |

---

## 7. Sai thường gặp

1. `"use client"` ở `layout.tsx` root → gần như cả app thành client.  
2. Fetch trong `useEffect` trong khi page có thể `async` server.  
3. Import `fs` / Prisma vào file client.  
4. Nghĩ Server Component = không có HTML interactivity cả trang — vẫn ghép client islands.

---

## Checklist

- [ ] Mặc định server; client khi cần interactivity  
- [ ] Island pattern: page server + button client  
- [ ] Props serialize được  
- [ ] Không đặt `"use client"` quá cao  

→ [11 — Data fetching Next](../11-next-data-fetching/theory.md)
