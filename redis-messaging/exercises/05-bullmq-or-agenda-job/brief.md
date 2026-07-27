# Bài 05 — BullMQ (retry)

**Độ khó:** ★★☆ · **Thời gian:** 75–100 phút · **Lý thuyết:** 07, 10  

## Setup

Redis shared + `npm i bullmq ioredis`.

## Yêu cầu

1. Queue tên `email`.  
2. Producer process: `add("welcome", { userId }, { attempts: 3, backoff: { type: "exponential", delay: 1000 } })`.  
3. Worker process **tách file**:  
   - nếu `job.attemptsMade < 2` → `throw new Error("fail")`  
   - lần 3 → log `sent` + succeed  
4. Quan sát log: attempt 0/1 fail, attempt 2 ok (BullMQ đếm attemptsMade theo phiên bản — ghi rõ bạn thấy gì).  
5. `my-answer.md`: DLQ / failed job xem ở đâu (BullMQ Dashboard ý hoặc `getFailed`)?

## Acceptance

- [ ] 2 process: producer + worker  
- [ ] Retry rõ trên log  
- [ ] Job cuối cùng completed  

[`solution.md`](./solution.md)
