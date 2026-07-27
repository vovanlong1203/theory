# 17 — Interview Q&A · Node.js (mid)

> Bank: [full-question-bank.md](./full-question-bank.md)

**Event loop là gì?** Một vòng xử lý callback/I/O; CPU sync block mọi request.

**`require` vs `import`?** CJS vs ESM; project mới dùng ESM + `"type":"module"`.

**Express middleware order?** `json` → auth → routes → error handler cuối.

**Nest Module/Provider?** DI container; singleton mặc định; controller gọi service.

**Prisma transaction chống oversell?** `updateMany` where `stock >= qty` + check `count`.

**N+1?** Loop query; sửa `include`/`select` một lần.

**JWT đâu lưu?** Memory/HttpOnly cookie tốt hơn localStorage (XSS); 401 vs 403.

**BullMQ vs Kafka?** Job/task vs event log nhiều consumer — xem redis-messaging.

**Worker tách process?** Scale/deploy độc lập, không chết job khi deploy API.

**Cluster/PM2?** Nhiều process Node; lưu ý sticky/session; K8s replicas tương đương.

## Red flags

`readFileSync` trong request · lưu plain password · không TX checkout · `any` tràn lan · test “sau”.

→ [18 — Mid prep](../18-mid-level-prep/theory.md)
