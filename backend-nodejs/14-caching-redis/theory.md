# 14 — Caching Redis (Node)

```ts
const key = `product:${id}`;
const hit = await redis.get(key);
if (hit) return JSON.parse(hit);

const row = await prisma.product.findUnique({ where: { id } });
if (row) await redis.set(key, JSON.stringify(row), "EX", 60);
return row;

// sau update
await redis.del(`product:${id}`);
```

Rate limit: `INCR` + `EXPIRE` theo IP/phút.

Không cache stock checkout. Multiplexer/`ioredis` 1 connection pool dùng chung.

## Checklist

- [ ] Cache-aside + TTL + DEL  
- [ ] Rate limit cơ bản  

→ [15 — Architecture](../15-architecture/theory.md)
