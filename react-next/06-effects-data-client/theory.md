# 06 — Effects · Fetch phía client

## 1. `useEffect` dùng để làm gì?

**Side effect** = việc tương tác ngoài luồng render thuần: fetch API, subscribe, timer, đụng DOM imperatively, sync với localStorage…

```jsx
useEffect(() => {
  // chạy sau khi paint (mặc định)
  return () => {
    // cleanup khi unmount hoặc trước lần effect sau
  };
}, [deps]);
```

| `deps` | Hành vi |
|--------|---------|
| `[]` | Chạy 1 lần sau mount (và Strict Mode dev có thể mount→unmount→mount) |
| `[a, b]` | Chạy lại khi `a` hoặc `b` đổi |
| (bỏ deps) | Chạy mỗi render — **gần như luôn sai** |

---

## 2. Không phải mọi thứ cần Effect

| Việc | Cách đúng |
|------|-----------|
| Tính derived: `fullName = first + last` | Tính trong render, không effect |
| Đổi state khi props đổi để “reset” | Đôi khi `key` remount component |
| Xử lý click | Event handler, không effect |

**Rule:** Effect = đồng bộ với **hệ thống ngoài** React.

---

## 3. Fetch data — pattern cơ bản + race

```jsx
function ProductDetail({ id }) {
  const [product, setProduct] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    setError(null);

    fetch(`/api/products/${id}`)
      .then((r) => {
        if (!r.ok) throw new Error("Load failed");
        return r.json();
      })
      .then((data) => {
        if (!cancelled) setProduct(data);
      })
      .catch((e) => {
        if (!cancelled) setError(e.message);
      })
      .finally(() => {
        if (!cancelled) setLoading(false);
      });

    return () => {
      cancelled = true; // tránh setState sau khi đổi id / unmount
    };
  }, [id]);

  if (loading) return <p>Đang tải…</p>;
  if (error) return <p role="alert">{error}</p>;
  if (!product) return null;
  return <h1>{product.name}</h1>;
}
```

**Race:** user đổi `id` nhanh → response cũ về sau đè data mới. Cleanup `cancelled` (hoặc `AbortController`) xử lý việc này.

```jsx
const ac = new AbortController();
fetch(url, { signal: ac.signal });
return () => ac.abort();
```

---

## 4. Strict Mode (dev) — đừng hoảng

React 18+ dev: mount → cleanup → mount lại để bắt thiếu cleanup.  
Effect “chạy 2 lần” trên dev **không** có nghĩa production luôn vậy. Hãy viết cleanup đúng.

---

## 5. Đồng bộ localStorage (ví dụ)

```jsx
function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    try {
      const raw = localStorage.getItem(key);
      return raw != null ? JSON.parse(raw) : initial;
    } catch {
      return initial;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
```

---

## 6. Khi nào cần thư viện (TanStack Query…)?

Client fetch lặp lại: cache, retry, dedupe, invalidation → thư viện giúp.  
**Học sau** khi tự viết loading/error/race thành thạo.  
Với **Next App Router**, nhiều data nên fetch **server** (ch.11) thay vì mọi thứ `useEffect`.

---

## 7. Dependency array — sai thường gặp

```jsx
// Thiếu id → stale closure / không refetch
useEffect(() => {
  load(id);
}, []); // eslint sẽ cảnh báo — sửa: [id]
```

Object/function deps tạo mới mỗi render → effect chạy liên tục. Giải pháp: deps nguyên thủy, hoặc ổn định hóa có chủ đích (không `useCallback` lung tung).

---

## Checklist

- [ ] Biết khi nào dùng / không dùng effect  
- [ ] Fetch có loading, error, cleanup race  
- [ ] Đúng dependency array  
- [ ] Hiểu Strict Mode double-invoke dev  

→ [07 — Composition patterns](../07-composition-patterns/theory.md)
