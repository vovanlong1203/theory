# Bài 11 — Integration tests (WebApplicationFactory)

**★★★** · ~2 giờ · Lý thuyết 12

## Yêu cầu

1. Project `Lab11.IntegrationTests` reference API.  
2. `public partial class Program { }` trong API (nếu thiếu).  
3. `WebApplicationFactory<Program>`:  
   - Thay connection string → Postgres test **hoặc** SQLite in-memory  
   - Thay `IEmailSender` bằng noop  
4. Test: `POST /products` → 201; `GET` theo Location → 200 + body khớp.  
5. Test: place order hết hàng → 409.  
6. (Ưu tiên) Testcontainers Postgres nếu Docker sẵn; không thì SQLite ghi rõ hạn chế trong `my-answer.md`.  
7. `dotnet test` pass.

## Acceptance

- [ ] Factory override DI hoạt động  
- [ ] Ít nhất 2 test HTTP end-to-end  
- [ ] Email không gửi thật  

[`solution.md`](./solution.md)
