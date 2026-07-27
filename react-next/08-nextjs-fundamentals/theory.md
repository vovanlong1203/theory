# 08 — Next.js fundamentals

## 1. Next.js là gì?

**Framework React** (do Vercel duy trì) thêm:

- File-based routing  
- Rendering phía server (SSR / RSC)  
- Tối ưu ảnh, font, bundling  
- API routes / Server Actions  
- Production conventions  

Bạn vẫn viết React; Next quyết định **ở đâu** code chạy (server/client) và **khi nào** HTML được tạo.

---

## 2. Vì sao doanh nghiệp dùng Next?

| Nhu cầu | Next giúp |
|---------|-----------|
| SEO / first content | HTML từ server |
| Nhiều trang / layout lồng | App Router |
| Gọi DB gần server | Server Components / Route Handlers |
| Deploy chuẩn | Build + conventions |

React Vite SPA vẫn tốt cho dashboard nội bộ; **site content + full-stack JS** hay chọn Next.

---

## 3. Hai hệ routing (biết để không lẫn)

| | **App Router** (`app/`) | **Pages Router** (`pages/`) |
|--|-------------------------|-----------------------------|
| Hiện tại | Hướng chính, RSC | Legacy / nhiều codebase cũ |
| Data | `async` Server Components, `fetch` | `getServerSideProps`, etc. |
| Học mới | **Ưu tiên App Router** | Đọc khi maintain dự án cũ |

Tài liệu này = **App Router**.

---

## 4. Rendering — từ vựng cần có

| Thuật ngữ | Ý |
|-----------|---|
| **RSC (React Server Components)** | Component chạy mặc định trên server; không gửi bundle JS component đó cho client (trừ con client) |
| **Client Component** | Có `"use client"`; hydration + state/effect/browser APIs |
| **SSR** | HTML render mỗi request (dynamic) |
| **SSG / static** | HTML tạo lúc build / cache lâu |
| **Streaming** | Gửi HTML dần (Suspense / `loading.tsx`) |

Chi tiết ranh giới: ch.10. Data: ch.11.

---

## 5. Cấu trúc project tối thiểu

```text
app/
  layout.tsx      # shell HTML chung
  page.tsx        # route "/"
  globals.css
package.json
next.config.ts
```

Tạo project:

```bash
npx create-next-app@latest
```

Chọn TypeScript + App Router (khuyến nghị).

---

## 6. Ví dụ page đầu

```tsx
// app/page.tsx
export default function HomePage() {
  return (
    <main>
      <h1>MiniShop</h1>
      <p>Trang chủ</p>
    </main>
  );
}
```

```tsx
// app/layout.tsx
import type { ReactNode } from "react";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="vi">
      <body>{children}</body>
    </html>
  );
}
```

---

## 7. React thuần vs Next — khi nào dùng gì trong đầu

```text
Học hook / state / form     → React (Vite cũng được)
Làm product có route + SEO  → Next
Gọi DB trực tiếp từ UI tree → Server Component / Server Action (Next)
Interactivity (click, input)→ Client Component
```

---

## Checklist

- [ ] Biết Next = React framework + server  
- [ ] Ưu tiên App Router khi học mới  
- [ ] Phân biệt RSC vs Client ở mức tên  
- [ ] Tạo được `layout.tsx` + `page.tsx`  

→ [09 — App Router](../09-app-router/theory.md)
