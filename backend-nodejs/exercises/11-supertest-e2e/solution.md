# Đáp án 11

```ts
const res = await request(app).post("/products").send({ name: "Áo", price: 100, stock: 1 });
expect(res.status).toBe(201);
```
