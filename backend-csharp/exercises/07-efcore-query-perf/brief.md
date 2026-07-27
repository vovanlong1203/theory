# Bài 07 — EF Core query & trừ kho an toàn

**★★★** · ~2 giờ · Lý thuyết 09 · Nền: bài 06

## Yêu cầu

1. **N+1 demo:** `GET /orders-naive` load orders rồi đọc `Items.Count` (hoặc tương đương) — bật log SQL, chụp/ghi số query.  
2. **Sửa:** `GET /orders` dùng projection hoặc `Include` + `AsNoTracking` — chứng minh ít query hơn.  
3. `GET /products` phải projection DTO (không materialize entity rồi map).  
4. **Place order an toàn:**  
   - Transaction  
   - Trừ stock bằng `ExecuteUpdateAsync` với `WHERE Stock >= qty` (hoặc kiểm tra `affected == 0` → 409)  
   - Không “đọc stock rồi ghi lại” kiểu race  
5. (Optional) Optimistic concurrency: thêm `RowVersion`/`xmin` trên Product, demo 409 khi conflict.  
6. `my-answer.md`: paste SQL / log trước-sau N+1 + giải thích vì sao `WHERE stock >=` cần thiết.

## Acceptance

- [ ] Log SQL chứng minh N+1 đã sửa  
- [ ] 2 request song song mua hết stock → không âm kho  
- [ ] Projection trên list products  
- [ ] 409 khi hết hàng  

[`solution.md`](./solution.md)
