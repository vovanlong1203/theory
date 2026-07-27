# 15 — Architecture: layered · clean-lite · vertical slice

## 1. Layered (đủ cho hầu hết dự án mid)

```text
Shop.Api              endpoint/controller, DTO, mapping, auth
Shop.Application      service nghiệp vụ, interface (IEmailSender)
Shop.Domain           entity, enum, exception nghiệp vụ, rule
Shop.Infrastructure   DbContext, EF config, email/payment client, Redis
```

Chiều phụ thuộc: `Api → Application → Domain`, `Infrastructure → Domain` (và Api reference Infrastructure chỉ để đăng ký DI).

Domain **không** biết EF/HTTP nếu làm chặt; ở mức mid, entity + EF config chung một project cũng chấp nhận được — miễn nhất quán và giải thích được.

## 2. Clean-lite: quy tắc quan trọng nhất

Nghiệp vụ không phụ thuộc chi tiết hạ tầng: `OrderService` phụ thuộc `IEmailSender`, không phụ thuộc `SmtpClient`. Đổi SMTP → SES chỉ sửa Infrastructure.

## 3. Vertical slice (theo feature)

```text
Features/
  Orders/
    PlaceOrder/
      PlaceOrderRequest.cs
      PlaceOrderHandler.cs
      PlaceOrderEndpoint.cs
      PlaceOrderValidator.cs
    GetOrder/
```

Ưu: sửa 1 feature chỉ mở 1 folder. Nhược: lặp code nếu không tách chung. Rất phổ biến trong .NET hiện đại (thường kèm MediatR — nhưng **viết tay handler trước** để hiểu).

## 4. Repository — cần không?

| Tình huống | Khuyến nghị |
|-----------|-------------|
| CRUD thường | Dùng `DbContext` trực tiếp trong service (EF đã là repo + UoW) |
| Query nghiệp vụ phức tạp, lặp nhiều | Repo có method **theo nghiệp vụ**: `GetOpenOrdersForUserAsync` |
| Muốn test không DB | Interface ở Application + implement EF ở Infrastructure |

Anti-pattern: `IRepository<T>` generic chỉ bọc lại `DbSet<T>` — thêm tầng, mất `IQueryable`, không thêm giá trị.

## 5. Mapping entity ↔ DTO

```csharp
// tay (rõ ràng, không magic)
static ProductDto ToDto(Product p) => new(p.Id, p.Name, p.Price);

// projection trực tiếp trong query (tốt nhất cho read)
.Select(p => new ProductDto(p.Id, p.Name, p.Price))
```

AutoMapper tiện khi rất nhiều DTO, nhưng khó debug + dễ query cả entity. Mid-level: map tay/projection là lựa chọn an toàn.

## 6. Transaction & Unit of Work

`SaveChangesAsync` = unit of work sẵn có. Nhiều `SaveChanges` trong 1 nghiệp vụ = nhiều transaction → dùng `BeginTransactionAsync` khi cần nguyên tử.

## 7. Cấu trúc thư mục ví dụ (dùng cho capstone)

```text
Shop.sln
src/
  Shop.Api/
    Program.cs
    Endpoints/{ProductEndpoints,OrderEndpoints,AuthEndpoints}.cs
    Contracts/  (record DTO)
    Middleware/GlobalExceptionHandler.cs
  Shop.Application/
    Orders/{IOrderService,OrderService}.cs
    Abstractions/{IEmailSender,IClock,IEventPublisher}.cs
  Shop.Domain/
    Entities/{Product,Order,OrderItem,OutboxMessage}.cs
    Exceptions/
  Shop.Infrastructure/
    Persistence/{AppDbContext,Configurations/}
    Messaging/{RedisEventPublisher}.cs
    Email/{SmtpEmailSender,NoopEmailSender}.cs
tests/
  Shop.UnitTests/
  Shop.IntegrationTests/
```

## 8. Trả lời PV “kiến trúc project của bạn?”

Nêu 4 điểm: (1) tách tầng nào, (2) chiều phụ thuộc, (3) nghiệp vụ nằm ở đâu, (4) test được nhờ đâu. Kèm 1 trade-off thật (“chưa tách Domain thuần vì project nhỏ, EF entity dùng luôn làm domain model”).

---

## Checklist

- [ ] Vẽ được 4 layer + chiều mũi tên  
- [ ] Giải thích khi nào cần/không cần repository  
- [ ] Chọn 1 style (layered hoặc vertical slice) và nhất quán  
- [ ] Nói được 1 trade-off của lựa chọn  

→ [16 — Docker & CI/CD .NET](../16-docker-cicd-dotnet/theory.md)
