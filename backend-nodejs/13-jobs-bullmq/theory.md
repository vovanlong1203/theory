# 13 — Jobs · BullMQ · Outbox

> Nối [redis-messaging](../../redis-messaging/)

## BullMQ

```ts
import { Queue, Worker } from "bullmq";
const connection = { host: "127.0.0.1", port: 6379 };

const emailQueue = new Queue("email", { connection });
await emailQueue.add("welcome", { userId }, {
  attempts: 3,
  backoff: { type: "exponential", delay: 1000 },
  jobId: `email:order:${orderId}`, // idempotent
});

new Worker("email", async (job) => {
  await sendEmail(job.data);
}, { connection });
```

Tách process `api` và `worker` trong Compose.

## Outbox

Trong cùng TX Prisma: tạo order + `OutboxMessage`. Relay poll → `queue.add` → mark published. Consumer: bảng `ProcessedEvent`.

## Checklist

- [ ] Queue + worker tách process  
- [ ] Retry / jobId  
- [ ] Outbox không dual-write  

→ [14 — Caching Redis](../14-caching-redis/theory.md)
