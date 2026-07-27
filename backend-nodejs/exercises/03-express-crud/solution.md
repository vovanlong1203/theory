# Đáp án 03

```ts
const store = new Map<string, Product>();
app.post("/products", (req, res) => {
  const id = crypto.randomUUID();
  const p = { id, ...req.body };
  store.set(id, p);
  res.status(201).location(`/products/${id}`).json(p);
});
```
