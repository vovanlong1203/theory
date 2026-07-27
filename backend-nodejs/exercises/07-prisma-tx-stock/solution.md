# Đáp án 07

```ts
await prisma.$transaction(async (tx) => {
  const r = await tx.product.updateMany({
    where: { id, stock: { gte: qty } },
    data: { stock: { decrement: qty } },
  });
  if (r.count === 0) throw Object.assign(new Error("oos"), { status: 409 });
  // create order...
});
```
