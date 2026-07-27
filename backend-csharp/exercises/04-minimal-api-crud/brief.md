# Bài 04 — Minimal API CRUD (in-memory)

**★★☆** · 90 phút · Lý thuyết 06

Chưa dùng DB — lưu trong `ConcurrentDictionary` để tập trung vào API design.

## Setup

```bash
dotnet new webapi -n Lab04.Api --use-minimal-apis
```

## Yêu cầu

1. Endpoint group `/products`:  
   - `GET /products?page=1&size=10&keyword=` → 200, có paginate + filter theo tên  
   - `GET /products/{id:guid}` → 200 / 404  
   - `POST /products` → 201 + header `Location`  
   - `PUT /products/{id:guid}` → 204 / 404  
   - `DELETE /products/{id:guid}` → 204 / 404  
2. DTO là `record`: `ProductDto`, `CreateProductRequest`, `UpdateProductRequest`. Không lộ model nội bộ.  
3. Store: `ConcurrentDictionary<Guid, Product>` đăng ký **singleton**.  
4. Response list trả `{ items, page, size, total }`.  
5. Swagger chạy được, thử toàn bộ endpoint từ UI.  
6. Route constraint `:guid` (gọi `/products/abc` → 404, không 500).

## Acceptance

- [ ] 5 endpoint đúng status code  
- [ ] `Location` trỏ đúng resource mới  
- [ ] Paginate + filter hoạt động  
- [ ] Test bằng Swagger hoặc `curl` (lưu lệnh vào `my-answer.md`)  

[`solution.md`](./solution.md)
