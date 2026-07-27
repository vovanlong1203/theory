# 04 — Redis cache patterns

## 1. Cache-aside (phổ biến nhất)

```text
Đọc:
  1) GET cache
  2) miss → đọc DB → SET cache + TTL → trả

Ghi:
  1) ghi DB
  2) DEL / invalidate key (hoặc cập nhật cache)
```

```ts
async function getProduct(id: string) {
  const key = `product:${id}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const product = await db.product.findUnique({ where: { id } });
  if (product) {
    await redis.set(key, JSON.stringify(product), "EX", 60);
  }
  return product;
}

async function updateProduct(id: string, data: object) {
  await db.product.update({ where: { id }, data });
  await redis.del(`product:${id}`);
}
```

---

## 2. Vấn đề cổ điển

| Vấn đề | Ý | Giảm |
|--------|---|------|
| **Stampede** | Miss hàng loạt đập DB | Lock / singleflight / stale-while-revalidate |
| **Stale** | Cache cũ hơn DB | TTL ngắn + invalidate khi ghi |
| **Thundering herd** | Key hết hạn cùng lúc | TTL jitter (+ random vài giây) |

---

## 3. Không cache

- Số dư ví / stock lúc checkout (source of truth = DB + transaction)  
- Data theo user nhạy cảm nếu key đoán được + không auth  

---

## 4. Read-through / write-through (biết tên)

Lib/proxy tự load DB — ít tự viết hơn cache-aside.

---

## Checklist

- [ ] Viết được cache-aside đọc/ghi  
- [ ] Biết stampede + jitter  
- [ ] Không cache stock làm chân lý  

→ [05 — Redis app patterns](../05-redis-app-patterns/theory.md)
