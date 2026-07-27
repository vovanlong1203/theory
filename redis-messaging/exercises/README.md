# Thực hành Redis · Queue · Kafka · Batch

> [HOC-TU-CODE.md](../../HOC-TU-CODE.md) · Lịch: [PRACTICE-PATH.md](./PRACTICE-PATH.md) · Template: [_template.md](./_template.md)  
> Infra: [`_shared/`](./_shared/) (`compose.redis.yaml`, `compose.redpanda.yaml`)

## Cách làm mỗi bài

1. Đọc `brief.md` → copy `_template.md` → `my-answer.md`.  
2. Tự code / gõ lệnh (ưu tiên ≥25–40 phút).  
3. Chỉ mở `solution.md` để đối chiếu.  
4. Ghi 3 dòng bài học + tự chấm /10.

| # | Bài | Focus | ★ | Thời gian |
|---|-----|--------|---|-----------|
| [00](./00-drills/) | Drills | Khái niệm nhanh | ★ | 20–30p |
| [01](./01-redis-cli-basics/) | redis-cli | SET/GET/TTL/structures | ★ | 30–45p |
| [02](./02-redis-cache-aside/) | Cache-aside | Node + Redis | ★★ | 60–90p |
| [03](./03-redis-rate-limit-lock/) | Rate limit + lock | INCR / SET NX | ★★ | 60–90p |
| [04](./04-redis-list-queue-worker/) | List queue | LPUSH/BRPOP worker | ★★ | 60–90p |
| [05](./05-bullmq-or-agenda-job/) | BullMQ job | retry email giả | ★★ | 75–100p |
| [06](./06-kafka-compose-play/) | Kafka local | produce/consume | ★★ | 60–90p |
| [07](./07-batch-csv-worker/) | Batch chunk | cursor resume | ★★ | 45–75p |
| [08](./08-outbox-relay/) | Outbox relay | DB→queue | ★★★ | 90–120p |
| [09](./09-capstone-async-minishop/) | Capstone | MiniShop async | ★★★ | 1–2 ngày |

Cần Docker. Không copy solution rồi “chạy thử” — đó không phải học.
