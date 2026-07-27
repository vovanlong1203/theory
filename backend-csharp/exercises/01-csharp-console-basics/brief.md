# Bài 01 — Console: type, record, nullable

**★☆☆** · 45–60 phút · Lý thuyết 01–03

## Setup

```bash
dotnet new console -n Lab01
cd Lab01
```

Bật nullable trong `.csproj` nếu chưa: `<Nullable>enable</Nullable>`.

## Yêu cầu

1. `record Product(Guid Id, string Name, decimal Price, int Stock)`.  
2. `enum OrderStatus { Pending, Paid, Shipped, Canceled }`.  
3. `record OrderItem(Product Product, int Qty)` với property computed `Subtotal`.  
4. Class `Order` có `List<OrderItem> Items`, `Total` (tính từ items), `Status`.  
5. Method `string Describe(OrderStatus status)` dùng **switch expression** trả tiếng Việt.  
6. In ra console: 1 order 2 item, tổng tiền format tiền (`{total:N0} đ`).  
7. Demo nullable: hàm `Product? FindByName(string name)` trả `null` khi không thấy; xử lý bằng `is null` hoặc `??`.  
8. Chứng minh `decimal` vs `double`: in `0.1 + 0.2 == 0.3` cho cả hai kiểu.

## Acceptance

- [ ] Build không warning nullable  
- [ ] Total đúng, format đẹp  
- [ ] Switch expression có nhánh mặc định  
- [ ] `my-answer.md`: kết quả so sánh decimal/double + 1 câu giải thích  

[`solution.md`](./solution.md)
