# Bài 02 — LINQ & collections

**★★☆** · 60–75 phút · Lý thuyết 04

## Dữ liệu

Tự tạo list ≥8 `Order(Guid Id, Guid UserId, decimal Total, OrderStatus Status, DateTime CreatedAt)` trong console app (nhiều user, nhiều status, ngày khác nhau).

## Yêu cầu (mỗi ý 1 câu LINQ)

1. Đơn `Paid` có `Total > 200_000`, sắp xếp mới nhất trước.  
2. Tổng doanh thu các đơn `Paid`.  
3. Đếm đơn theo `Status` → in `Status: count`.  
4. Doanh thu theo ngày (`GroupBy` `CreatedAt.Date`), sắp xếp theo ngày.  
5. Top 3 user theo tổng chi tiêu (`GroupBy` + `Sum` + `OrderByDescending` + `Take`).  
6. `Dictionary<Guid, Order>` theo Id.  
7. Có đơn nào `Canceled` không (`Any`)? Đơn đầu tiên `> 1_000_000` (`FirstOrDefault`, xử lý null)?  
8. Paginate: page 2, size 3.  
9. **Deferred execution:** tạo `var q = orders.Where(...)`, in count, thêm 1 order vào list, in count lại → giải thích kết quả.

## Acceptance

- [ ] 9 ý chạy đúng  
- [ ] Ý 9 giải thích được vì sao count thay đổi  
- [ ] Không dùng `for` thay cho LINQ ở ý 1–8  

[`solution.md`](./solution.md)
