# 07 — RabbitMQ & cloud queues (SQS) · BullMQ

## 1. RabbitMQ (ý)

- Exchange → route → Queue → Consumer  
- Ack thủ công sau khi xử lý xong  
- DLX/DLQ cấu hình được  

Compose học:

```yaml
services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672" # UI guest/guest
```

---

## 2. AWS SQS (ý)

- Queue managed, visibility timeout  
- Good với AWS ecosystem  
- Không cần tự vận hành broker  

---

## 3. Redis + BullMQ (Node — rất hay gặp)

Job queue trên Redis: delay, retry, concurrency, dashboard.

```ts
import { Queue, Worker } from "bullmq";

const emailQueue = new Queue("email", { connection: { host: "redis" } });

await emailQueue.add("welcome", { userId: 42 }, { attempts: 3, backoff: { type: "exponential", delay: 1000 } });

const worker = new Worker(
  "email",
  async (job) => {
    await sendEmail(job.data.userId);
  },
  { connection: { host: "redis" } }
);
```

API chỉ `add` job; process chạy service `worker` riêng (Docker Compose).

---

## 4. So nhanh

| | RabbitMQ | SQS | BullMQ/Redis |
|--|----------|-----|--------------|
| Vận hành | Tự / managed | Fully managed | Cần Redis |
| Tính năng | Routing mạnh | Đơn giản | Job delay/retry tiện Node |
| Chọn khi | Nhiều pattern AMQP | AWS-native | App Node sẵn Redis |

---

## Checklist

- [ ] Biết ack + retry  
- [ ] BullMQ hoặc Rabbit — chọn 1 để lab  

→ [08 — Kafka fundamentals](../08-kafka-fundamentals/theory.md)
