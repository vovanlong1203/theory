# Đáp án 02

```ts
import Redis from "ioredis";

const redis = new Redis(process.env.REDIS_URL ?? "redis://127.0.0.1:6379");
const db = new Map<string, { id: string; name: string; price: number }>([
  ["1", { id: "1", name: "Áo", price: 100 }],
]);

export async function getProduct(id: string) {
  const key = `product:${id}`;
  const hit = await redis.get(key);
  if (hit) {
    console.log("CACHE HIT");
    return JSON.parse(hit);
  }
  console.log("CACHE MISS");
  const row = db.get(id) ?? null;
  if (row) await redis.set(key, JSON.stringify(row), "EX", 60);
  return row;
}

export async function updateProduct(id: string, patch: Partial<{ name: string; price: number }>) {
  const cur = db.get(id);
  if (!cur) return null;
  const next = { ...cur, ...patch };
  db.set(id, next);
  await redis.del(`product:${id}`);
  return next;
}

// demo
await getProduct("1");
await getProduct("1");
await updateProduct("1", { name: "Áo thun" });
await getProduct("1");
await redis.quit();
```

**DEL vs set lại cache:** write-through dễ lệch nếu nhiều field/writer; invalidate đơn giản, lần đọc sau tự fill từ DB.
