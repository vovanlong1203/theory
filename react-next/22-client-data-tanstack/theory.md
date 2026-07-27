# 22 — Client data: TanStack Query (học khi cần)

> Next App Router: **ưu tiên fetch Server Component**.  
> TanStack Query (React Query) dùng khi data **client-heavy**: dashboard filter liên tục, polling, cache dùng chung nhiều màn.

---

## 1. `useEffect` + fetch thiếu gì?

Tự viết (ch.06) phải lo: cache, dedupe, retry, stale, invalidate sau mutation, loading nhiều component cùng lúc.

TanStack Query gói các việc đó.

---

## 2. Mental model

```text
queryKey = danh tính data ["product", id]
queryFn  = async () => fetch...
cache    = giữ data theo key
invalidateQueries = đánh dấu stale → refetch
```

```tsx
"use client";
import { useQuery } from "@tanstack/react-query";

function ProductDetail({ id }: { id: string }) {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ["product", id],
    queryFn: () => fetch(`/api/products/${id}`).then((r) => r.json()),
  });

  if (isPending) return <p>Đang tải…</p>;
  if (isError) return <p role="alert">{error.message}</p>;
  return <h1>{data.name}</h1>;
}
```

Cần `QueryClientProvider` bọc app (client providers layout).

---

## 3. Mutation + invalidate

```tsx
const qc = useQueryClient();
const mutation = useMutation({
  mutationFn: (body) =>
    fetch("/api/products", { method: "POST", body: JSON.stringify(body) }),
  onSuccess: () => {
    qc.invalidateQueries({ queryKey: ["products"] });
  },
});
```

---

## 4. Khi nào **không** cần

| Tình huống | Nên |
|------------|-----|
| List/detail SEO, data từ DB | Server Component + Server Action |
| Form CRUD đơn giản Next | Server Action + revalidatePath |
| Một fetch mount đơn giản | `useEffect` vẫn OK học |

Đừng thêm React Query “cho hiện đại” khi RSC đủ.

---

## 5. Checklist

- [ ] Biết queryKey / invalidate  
- [ ] Biết đặt Provider đúng (client)  
- [ ] Chọn được: RSC vs TanStack  

## Frontend “mở rộng” đã đủ khi…

Xong ch.18–22 + bài 14–17: a11y form, auth gate, 1 test, ảnh/lazy — đủ mid FE kèm fullstack.

→ Bài tập [14–17](../exercises/README.md)
