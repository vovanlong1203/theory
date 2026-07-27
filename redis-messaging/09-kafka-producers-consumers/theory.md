# 09 — Kafka producers & consumers

## 1. Producer

```text
send(topic, key, value)
```

- `acks=all` + replication → an toàn hơn (chậm hơn)  
- Idempotent producer (config) giảm duplicate khi retry  

---

## 2. Consumer group

```text
Group "email-service": mỗi partition ≤ 1 consumer trong group
Group "analytics": đọc độc lập cùng topic
```

Scale: tăng consumer ≤ số partition.

---

## 3. Commit offset

- Auto commit: tiện, rủi mất/trùng khi crash  
- Manual commit sau xử lý xong → at-least-once rõ hơn  

Consumer phải **idempotent** (xem ch.11).

---

## 4. Poison message

Fail mãi → skip + DLQ topic / alert — không block partition forever.

---

## 5. Schema (biết)

JSON lúc học; prod hay Avro/Protobuf + Schema Registry.

---

## Checklist

- [ ] Key → partition  
- [ ] Group độc lập  
- [ ] Commit sau xử lý + idempotent  

→ [10 — Batch & workers](../10-batch-workers/theory.md)
