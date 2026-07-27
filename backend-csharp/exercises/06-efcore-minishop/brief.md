# Bài 06 — EF Core MiniShop (Postgres)

**★★☆** · ~2 giờ · Lý thuyết 08

## Setup

```bash
cd backend-csharp/exercises
docker compose -f _shared/compose.dev.yaml up -d

dotnet new webapi -n Lab06.Api --use-minimal-apis
cd Lab06.Api
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef   # nếu chưa có
```

Connection string: xem [`_shared/connection-strings.md`](../_shared/connection-strings.md).

## Yêu cầu

1. Entity: `Product` (Id, Name, Price `decimal`, Stock, CreatedAt), `Order` (Id, UserId, Total, CreatedAt), `OrderItem` (Id, OrderId, ProductId, Qty, UnitPrice).  
2. `AppDbContext` + Fluent config: table name, `HasPrecision(18,2)` cho tiền, FK, cascade delete items khi xóa order.  
3. Migration `InitialCreate` + `database update` chạy được.  
4. Seed Development: ≥3 products nếu bảng trống.  
5. Endpoints:  
   - `GET /products` (AsNoTracking + DTO)  
   - `POST /products`  
   - `POST /orders` body `{ userId, items: [{ productId, qty }] }` — tạo order + items, tính Total từ UnitPrice snapshot  
6. `my-answer.md`: lệnh `dotnet ef` đã chạy + vì sao lưu `UnitPrice` trên OrderItem.

## Acceptance

- [ ] Migration apply, Postgres có 3 bảng  
- [ ] POST order tạo được Order + OrderItems  
- [ ] GET products không trả navigation loop  
- [ ] Money dùng `decimal` + precision  

[`solution.md`](./solution.md)
