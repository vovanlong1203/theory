# Bài 03 — Rate limit + distributed lock

**Độ khó:** ★★☆ · **Thời gian:** 60–90 phút · **Lý thuyết:** 05  

## A. Rate limit

1. Hàm `rateLimit(ip, limit=5)` dùng Redis `INCR` + `EXPIRE` (cửa sổ ~60s).  
2. Quá limit → trả `false` / HTTP 429 (Express/Fastify optional).  
3. Demo: gọi 6 lần liên tiếp — lần 6 bị chặn.

## B. Lock

1. `SET lock:demo 1 NX EX 10`.  
2. Process A giữ lock, chạy `sleep`/công việc giả 5s.  
3. Process B cùng lúc phải **không** lấy được lock (fail hoặc retry).  
4. A xong thì `DEL` (hoặc đợi TTL hết).

## Câu hỏi (`my-answer.md`)

Lock Redis có thay được transaction trừ kho Postgres không? Vì sao?

## Acceptance

- [ ] Rate limit chặn đúng lần 6  
- [ ] 2 terminal/process chứng minh lock  
- [ ] Trả lời câu hỏi C  

[`solution.md`](./solution.md)
