# 09 — Query performance & transactions

## N+1

```ts
// XẤU
const orders = await prisma.order.findMany();
for (const o of orders) {
  const items = await prisma.orderItem.findMany({ where: { orderId: o.id } });
}

// TỐT
const orders = await prisma.order.findMany({
  include: { items: true },
});
// hoặc select projection
```

Bật log: `log: ['query']` trong PrismaClient.

## Transaction trừ kho

```ts
await prisma.$transaction(async (tx) => {
  const updated = await tx.product.updateMany({
    where: { id: productId, stock: { gte: qty } },
    data: { stock: { decrement: qty } },
  });
  if (updated.count === 0) throw new OutOfStockError();

  await tx.order.create({
    data: {
      userId,
      total,
      items: { create: [{ productId, qty, unitPrice }] },
    },
  });
});
```

`updateMany` + `count === 0` = chống race (không đọc-rồi-ghi).

## Isolation

Mặc định DB; cần serializable/lock thì nghiên cứu `SELECT … FOR UPDATE` qua `$queryRaw` khi thật sự cần.

## Checklist

- [ ] Không N+1  
- [ ] `$transaction` + trừ kho an toàn  
- [ ] Pagination + orderBy  

→ [10 — Validation](../10-validation-dto/theory.md)
