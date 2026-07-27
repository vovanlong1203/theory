# Đáp án gợi ý — 05 Race

```tsx
useEffect(() => {
  const ac = new AbortController();
  setLoading(true);
  setError(null);

  fetch(`https://jsonplaceholder.typicode.com/posts/${id}`, {
    signal: ac.signal,
  })
    .then((r) => {
      if (!r.ok) throw new Error("HTTP " + r.status);
      return r.json();
    })
    .then((data) => setData(data))
    .catch((e) => {
      if (e.name === "AbortError") return;
      setError(e.message);
    })
    .finally(() => {
      if (!ac.signal.aborted) setLoading(false);
    });

  return () => ac.abort();
}, [id]);
```
