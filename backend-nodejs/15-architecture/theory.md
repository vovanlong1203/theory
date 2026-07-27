# 15 — Architecture (Node)

## Express layered

```text
routes → controllers → services → prisma/redis
```

## Nest package-by-feature

```text
products/
  products.module.ts
  products.controller.ts
  products.service.ts
  dto/
orders/
```

Domain không import Express `Request` nếu làm sạch. Service không gửi HTTP response — trả data/throw.

## Trả lời PV

Nêu: module boundary, nơi đặt TX, chỗ queue, trade-off Express vs Nest.

## Checklist

- [ ] Một style nhất quán  
- [ ] 1 trade-off nói được  

→ [16 — Docker & CI](../16-docker-cicd/theory.md)
