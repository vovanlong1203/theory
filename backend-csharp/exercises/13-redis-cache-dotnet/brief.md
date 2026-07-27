# Bài 13 — Redis cache-aside (.NET)

**★★☆** · ~75 phút · Lý thuyết 14

## Setup

Compose Redis từ `_shared`. Package: `Microsoft.Extensions.Caching.StackExchangeRedis`.

## Yêu cầu

1. `AddStackExchangeRedisCache` với `ConnectionStrings:Redis`.  
2. `GET /products/{id}`: cache-aside — miss → DB → SET TTL 60s; hit → không query DB (log HIT/MISS).  
3. `PUT/PATCH /products/{id}`: ghi DB rồi `RemoveAsync` key.  
4. Demo: get 2 lần (lần 2 HIT), update, get lại (MISS hoặc data mới).  
5. `my-answer.md`: vì sao `IMemoryCache` sai khi scale 2 pod.

## Acceptance

- [ ] HIT/MISS đúng  
- [ ] Invalidate sau update  
- [ ] Không cache stock làm chân lý checkout  

[`solution.md`](./solution.md)
