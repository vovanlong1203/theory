# Bài 02 — Cache-aside (Node/TS)

**Độ khó:** ★★☆ · **Thời gian:** 60–90 phút · **Lý thuyết:** 04  

## Setup

Redis từ [`_shared/compose.redis.yaml`](../_shared/compose.redis.yaml).  
Tự tạo folder bài (vd. `src/`), `npm i ioredis`, chạy bằng `npx tsx`.

## Yêu cầu

1. Fake DB = `Map` hoặc JSON file `products` (ít nhất 1 product id `"1"`).  
2. `getProduct(id)`:  
   - `GET product:{id}` → hit: log `CACHE HIT`, parse JSON  
   - miss: đọc DB, `SET` + `EX 60`, log `CACHE MISS`  
3. `updateProduct(id, patch)`: ghi DB rồi `DEL product:{id}`.  
4. **Demo script** (CLI hoặc main):  
   - get 2 lần → lần 2 phải HIT  
   - update tên  
   - get lại → data mới (MISS rồi set lại OK)  
5. Redis **không** là DB chính.

## Acceptance

- [ ] Log thấy HIT / MISS đúng thứ tự demo  
- [ ] Sau update không còn data cũ trong cache  
- [ ] `my-answer.md`: vì sao invalidate bằng `DEL` thay vì update cache?

[`solution.md`](./solution.md)
