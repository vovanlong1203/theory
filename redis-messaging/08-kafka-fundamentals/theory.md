# 08 — Kafka fundamentals

Kafka = **distributed commit log**. Producer append event; consumer đọc theo offset — có thể **replay**.

---

## 1. Khác queue cổ điển

| Queue (Rabbit/SQS) | Kafka |
|--------------------|-------|
| Message thường bị xóa sau ack | Giữ log theo retention |
| Competing consumers trên queue | Consumer group + partition |
| Khó nhiều subscriber độc lập | Nhiều group đọc cùng topic |

---

## 2. Khái niệm lõi

| Term | Ý |
|------|---|
| **Topic** | Kênh logic (`orders`, `payments`) |
| **Partition** | Phần của topic — song song + thứ tự **trong partition** |
| **Offset** | Vị trí đọc của consumer |
| **Consumer group** | Nhóm consumer chia partition |
| **Broker** | Server Kafka |
| **Retention** | Giữ bao lâu / bao nhiêu dung lượng |

```text
Topic orders
  Partition 0: m0 m1 m2 ...
  Partition 1: m0 m1 ...
```

Cùng `key` (vd `userId`) → cùng partition → thứ tự theo user.

---

## 3. Khi nào dùng Kafka

| Nên | Không cần |
|-----|-----------|
| Event nhiều service consume | Chỉ gửi email nền |
| Audit/event sourcing nhẹ | App 1 service |
| High throughput log | Team chưa sẵn ops |

Nhiều mid app: **Postgres + Redis + BullMQ** đủ; Kafka khi platform lớn hơn.

---

## 4. Compose học (Bitnami / Redpanda)

Redpanda/kafka image — lab local. Chi tiết bài 06 exercises.

---

## Checklist

- [ ] Topic / partition / offset / group  
- [ ] Thứ tự chỉ đảm bảo trong partition  
- [ ] Biết khi nào *không* dùng Kafka  

→ [09 — Producers & consumers](../09-kafka-producers-consumers/theory.md)
