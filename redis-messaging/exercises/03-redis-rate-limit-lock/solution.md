# Đáp án 03

```ts
import Redis from "ioredis";
const redis = new Redis();

async function rateLimit(ip: string, limit = 5) {
  const window = Math.floor(Date.now() / 60_000); // phút
  const key = `rl:${ip}:${window}`;
  const n = await redis.incr(key);
  if (n === 1) await redis.expire(key, 70);
  return n <= limit;
}

async function withLock(name: string, ttlSec: number, fn: () => Promise<void>) {
  const ok = await redis.set(`lock:${name}`, "1", "EX", ttlSec, "NX");
  if (!ok) throw new Error("locked");
  try {
    await fn();
  } finally {
    await redis.del(`lock:${name}`); // lab đơn giản; prod: compare-and-del token
  }
}

for (let i = 1; i <= 6; i++) {
  console.log(i, await rateLimit("127.0.0.1"));
}
```

**Lock ≠ trừ kho:** Redis lock không đảm bảo stock trong DB; crash giữa lock vẫn race. Cần `UPDATE products SET stock = stock - ? WHERE id = ? AND stock >= ?` trong TX (và idempotency order).
