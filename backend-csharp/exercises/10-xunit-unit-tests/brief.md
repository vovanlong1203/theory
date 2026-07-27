# Bài 10 — xUnit unit tests

**★★☆** · ~75 phút · Lý thuyết 12

## Setup

```bash
dotnet new xunit -n Lab10.Tests
dotnet add Lab10.Tests reference ../Lab06.Api   # hoặc project chứa OrderService
dotnet add package Moq
```

## Yêu cầu

1. Tách logic tính tiền / place order sang `OrderService` (hoặc `PriceCalculator`) có thể test độc lập.  
2. `[Fact]`: Total = sum(UnitPrice * Qty) đúng với VAT (nếu có) hoặc không VAT — chọn 1 quy tắc rõ.  
3. `[Theory]` + `[InlineData]`: ≥3 case biên (qty 0, giá lớn, nhiều dòng).  
4. Mock `IEmailSender`: sau PlaceOrder thành công → `SendAsync` gọi **đúng 1 lần**.  
5. Inject `IClock` (fake cố định) — không dùng `DateTime.UtcNow` trực tiếp trong service.  
6. `dotnet test` xanh.  
7. `my-answer.md`: vì sao không mock `DbContext` bằng Moq cho test query.

## Acceptance

- [ ] Fact + Theory pass  
- [ ] Moq Verify Times.Once  
- [ ] Clock injectable  
- [ ] Không `.Result` trong test  

[`solution.md`](./solution.md)
