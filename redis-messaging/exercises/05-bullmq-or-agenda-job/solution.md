# Đáp án 05

```ts
// producer.ts
import { Queue } from "bullmq";
const connection = { host: "127.0.0.1", port: 6379 };
const q = new Queue("email", { connection });
await q.add(
  "welcome",
  { userId: 1 },
  { attempts: 3, backoff: { type: "exponential", delay: 1000 } }
);
await q.close();

// worker.ts
import { Worker } from "bullmq";
const connection = { host: "127.0.0.1", port: 6379 };
new Worker(
  "email",
  async (job) => {
    console.log("attemptMade", job.attemptsMade, "data", job.data);
    if (job.attemptsMade < 2) throw new Error("fail");
    console.log("sent", job.data);
  },
  { connection }
);
```

Failed jobs: `Queue#getFailed()`, UI Bull Board / Arena.  
Production: alert khi fail hết attempts + idempotent handler.
