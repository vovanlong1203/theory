# Đáp án gợi ý — 17

```tsx
import Image from "next/image";

<Image
  src={p.imageUrl}
  alt={p.name}
  width={400}
  height={400}
  sizes="(max-width: 768px) 100vw, (max-width: 1024px) 50vw, 33vw"
/>
```

```tsx
// reviews-section.tsx
"use client";
import dynamic from "next/dynamic";
import { useState } from "react";

const HeavyReviews = dynamic(() => import("./heavy-reviews"), {
  loading: () => <p>Đang tải đánh giá…</p>,
});

export function ReviewsSection() {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button type="button" onClick={() => setOpen(true)}>
        Xem đánh giá
      </button>
      {open && <HeavyReviews />}
    </div>
  );
}
```

Hero: `<Image … priority />`.  
Giảm JS: chart/reviews không vào bundle initial cho đến khi bấm.
