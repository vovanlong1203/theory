# Bài 05 — DI lifetime + middleware + config

**★★☆** · 60–90 phút · Lý thuyết 07

## A. Chứng minh lifetime

1. Interface `IIdProvider` với `Guid Id { get; }` (gán trong constructor).  
2. Đăng ký 3 lần dưới 3 tên khác nhau: singleton, scoped, transient.  
3. Endpoint `GET /lifetime` inject cả 3 **hai lần** trong cùng request, trả 6 Guid.  
4. Gọi 2 request, ghi kết quả vào `my-answer.md` và giải thích Guid nào giống/khác.

## B. Middleware log

5. Middleware tự viết log: method, path, status, thời gian (ms).  
6. Thêm `X-Request-Id`: lấy từ header nếu có, không thì sinh mới; trả lại trong response và đưa vào log scope.

## C. Config & options

7. `appsettings.json`: section `Shop` gồm `Name`, `MaxItemsPerOrder`.  
8. Bind bằng options pattern + `ValidateDataAnnotations` + `ValidateOnStart`.  
9. Endpoint `GET /config` trả về options.  
10. Ghi đè `Shop__MaxItemsPerOrder=99` bằng biến môi trường → chứng minh env thắng file.

## Acceptance

- [ ] Giải thích đúng 6 Guid  
- [ ] Log có ms + request id  
- [ ] Xóa `Name` khỏi config → app **fail khi start** (ValidateOnStart)  
- [ ] Env override hoạt động  

[`solution.md`](./solution.md)
