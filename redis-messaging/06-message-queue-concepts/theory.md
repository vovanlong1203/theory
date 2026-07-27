# 06 — Message queue concepts

## 1. Thành phần

```text
Producer → Broker (queue) → Consumer / Worker
```

| Term | Ý |
|------|---|
| **Message** | Job/event payload |
| **Ack** | Consumer báo “xử lý xong” |
| **Nack / reject** | Thất bại → requeue hoặc DLQ |
| **Visibility timeout** | SQS: tạm ẩn message khi đang xử lý |
| **DLQ** | Dead letter queue — message fail nhiều lần |
| **At-least-once** | Có thể nhận trùng → cần idempotent |
| **At-most-once** | Có thể mất — ít dùng cho tiền |
| **Prefetch** | Consumer lấy bao nhiêu message song song |

---

## 2. Delivery semantics

Thực tế phổ biến: **at-least-once** + **idempotency key** / unique constraint.

---

## 3. Retry

```text
fail → wait backoff (1s, 5s, 30s) → retry
sau N lần → DLQ + alert
```

---

## 4. Competing consumers

Nhiều worker cùng queue → mỗi message chỉ **một** worker xử lý (load balance).  
Khác pub/sub broadcast.

---

## 5. Khi nào dùng queue

| Nên | Không bắt buộc |
|-----|----------------|
| Email, PDF, resize | CRUD đơn giản đã đủ nhanh |
| Webhook chậm/retry | Tăng độ phức tạp không lý do |
| Tách peak traffic | Team chưa monitor worker |

---

## Checklist

- [ ] Vẽ produce → ack → DLQ  
- [ ] Giải thích at-least-once  

→ [07 — RabbitMQ / SQS](../07-queue-rabbitmq-sqs/theory.md)
