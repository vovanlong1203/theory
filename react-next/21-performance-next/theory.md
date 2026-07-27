# 21 — Performance (Next / React · mức mid)

> Làm **đúng trước**, nhanh sau. Optimize khi đo được chậm — không premature.

---

## 1. Đo trước đã

| Công cụ | Việc |
|---------|------|
| Chrome Lighthouse / Performance | LCP, CLS, TBT ý tưởng |
| Network tab | JS bundle lớn? ảnh nặng? |
| React DevTools Profiler | Re-render thừa |
| `next build` output | Route nào ship nhiều KB |

Câu mid: “Chậm ở đâu?” trước “Thêm memo mọi chỗ”.

---

## 2. Ảnh — thắng nhanh

```tsx
import Image from "next/image";

<Image
  src={product.imageUrl}
  alt={product.name}
  width={400}
  height={400}
  sizes="(max-width: 768px) 100vw, 33vw"
/>
```

- Lazy load mặc định (trừ `priority` hero)  
- Cấu hình `images.remotePatterns` cho domain ngoài  
- Tránh ảnh 4000px cho thumbnail  

---

## 3. Giảm JS client

```text
Server Component mặc định
  → "use client" xuống thấp (island)
  → Ít thư viện lớn vào client bundle
```

Dynamic import component nặng (chart, editor):

```tsx
"use client";
import dynamic from "next/dynamic";

const HeavyChart = dynamic(() => import("./HeavyChart"), {
  loading: () => <p>Đang tải biểu đồ…</p>,
  ssr: false, // nếu chỉ browser
});
```

---

## 4. Fonts

```tsx
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin", "vietnamese"] });
// className={inter.className} trên body
```

Tránh tự host font chặn render nếu không cần.

---

## 5. Data & rendering

- Tránh waterfall: `Promise.all` khi độc lập (ch.11)  
- `loading.tsx` / Suspense → cảm giác nhanh (streaming)  
- Cache/revalidate hợp lý — đừng `no-store` mọi thứ  
- List dài: pagination / virtualize **khi** đo được (không mặc định)

---

## 6. React re-render — đủ biết

| Việc | Khi nào |
|------|---------|
| State đúng chỗ / tách component | Luôn nghĩ trước |
| `key` ổn định | List |
| `memo` / `useMemo` / `useCallback` | Sau khi Profiler chỉ ra chỗ nóng |
| Context value object mới mỗi render | Bọc value ổn định hoặc tách context |

**Đừng** `useMemo` mọi biến.

---

## 7. Checklist mid

- [ ] Dùng `next/image` + `alt` + `sizes`  
- [ ] Client island nhỏ  
- [ ] Dynamic import cho module nặng  
- [ ] Biết đọc Lighthouse sơ bộ  
- [ ] Không optimize mù  

## Không cần ngay

- Edge CDN tinh chỉnh toàn cầu  
- Micro-frontend  
- Tối ưu micro thứ tự 1ms  

→ [22 — Client data (TanStack Query)](../22-client-data-tanstack/theory.md)
