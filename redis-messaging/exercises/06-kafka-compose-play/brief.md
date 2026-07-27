# Bài 06 — Kafka API local (Redpanda)

**Độ khó:** ★★☆ · **Thời gian:** 60–90 phút · **Lý thuyết:** 08–09  

## Setup

```bash
cd redis-messaging/exercises
docker compose -f _shared/compose.redpanda.yaml up -d
docker compose -f _shared/compose.redpanda.yaml exec redpanda rpk cluster health
```

Broker ngoài host: `localhost:19092`.

## Việc phải làm

1. Tạo topic `orders` **-p 3** (3 partitions).  
2. Produce ≥5 message; dùng key `user-1` và `user-2` xen kẽ.  
3. Consume 1 group `g1` — đọc hết (hoặc timeout).  
4. Chạy **2 consumer cùng group `g2`** (2 terminal) — quan sát chia partition.  
5. `my-answer.md`: cùng key có vào cùng partition không? Vì sao?

## Acceptance

- [ ] Topic 3 partitions  
- [ ] Produce/consume chạy được  
- [ ] Ghi nhận 2 consumer cùng group  

[`solution.md`](./solution.md)
