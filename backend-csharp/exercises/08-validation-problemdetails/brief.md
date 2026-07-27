# Bài 08 — Validation + ProblemDetails

**★★☆** · ~75 phút · Lý thuyết 10

## Yêu cầu

1. `CreateProductRequest`: Name bắt buộc 2–200 ký tự, Price > 0, Stock ≥ 0.  
2. Dùng **DataAnnotations** *hoặc* **FluentValidation** (chọn 1, ghi rõ).  
3. Invalid body → 400 `ValidationProblemDetails` (có field errors).  
4. Exception nghiệp vụ `NotFoundException` / `OutOfStockException` → map qua `IExceptionHandler` thành 404 / 409 `ProblemDetails`.  
5. Exception không đoán trước → 500, **không** trả stack/detail nội bộ (Production).  
6. Endpoint cố ý `throw new Exception("secret")` để kiểm tra 500 an toàn.  
7. `my-answer.md`: JSON mẫu 400 và 409 bạn nhận được.

## Acceptance

- [ ] 400 có errors theo field  
- [ ] 409 Out of stock dạng ProblemDetails  
- [ ] 500 không lộ message nội bộ  
- [ ] `AddProblemDetails` + `UseExceptionHandler`  

[`solution.md`](./solution.md)
