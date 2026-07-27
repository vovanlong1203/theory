# Đáp án 13

```ts
const hit = await redis.get(key);
if (!hit) { /* db */ await redis.set(key, JSON.stringify(dto), "EX", 60); }
await redis.del(key); // after update
```
