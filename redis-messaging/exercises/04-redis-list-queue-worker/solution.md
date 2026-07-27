# Đáp án 04

```ts
// producer.ts
import Redis from "ioredis";
const redis = new Redis();
for (let i = 0; i < 5; i++) {
  await redis.lpush(
    "email:q",
    JSON.stringify({ to: `u${i}@x.com`, subject: `Hi ${i}` })
  );
}
await redis.quit();

// worker.ts
import Redis from "ioredis";
const redis = new Redis();
console.log("worker", process.pid);
while (true) {
  const res = await redis.brpop("email:q", 0);
  const msg = JSON.parse(res![1]);
  console.log("SEND", msg, "by", process.pid);
}
```

```bash
npx tsx producer.ts
npx tsx worker.ts &   # terminal 1
npx tsx worker.ts &   # terminal 2
```

**Mất message:** LIST pop là destructive — crash giữa chừng = mất job.  
Prod: BullMQ (retry), Redis Streams + ack, SQS visibility timeout.
