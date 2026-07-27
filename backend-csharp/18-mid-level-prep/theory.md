# 18 — Mid-level prep · Backend C#

## Must checklist (tick hết là đủ mid)

- [ ] Tạo solution nhiều project + DI đúng lifetime  
- [ ] CRUD API bằng minimal API **và** controller, status code đúng  
- [ ] EF Core: migration, quan hệ, projection, `AsNoTracking`, tránh N+1  
- [ ] Transaction + chống oversell + concurrency token  
- [ ] `async/await` sạch, `CancellationToken` xuyên suốt  
- [ ] Validation + `ProblemDetails` + global exception handler  
- [ ] JWT login + policy/role + ownership check  
- [ ] xUnit unit test + 1 integration test API  
- [ ] `BackgroundService` + outbox + idempotent consumer  
- [ ] Redis cache-aside + invalidate  
- [ ] Dockerfile multi-stage + Compose + CI `dotnet test`  
- [ ] Giải thích kiến trúc project + 1 trade-off  

## Lịch 21 ngày (≈2h/ngày)

| Ngày | Việc |
|------|------|
| 1–2 | Ch.01–02 + bài 00–01 |
| 3 | Ch.03 + refactor bài 01 theo interface |
| 4–5 | Ch.04–05 + bài 02–03 |
| 6–7 | Ch.06 + bài 04 |
| 8 | Ch.07 + bài 05 |
| 9–11 | Ch.08–09 + bài 06–07 |
| 12 | Ch.10 + bài 08 |
| 13 | Ch.11 + bài 09 |
| 14–15 | Ch.12 + bài 10–11 |
| 16 | Ch.13 + bài 12 |
| 17 | Ch.14 + bài 13 |
| 18 | Ch.16 + bài 14 |
| 19–20 | Ch.15 + capstone 15 |
| 21 | Ch.17 + mock PV |

## Mock round 1 — Coding (60 phút)

Đề: API `POST /orders` cho MiniShop.

- Nhận `{ userId, items: [{ productId, qty }] }`  
- Kiểm tra tồn kho, trừ kho **an toàn**, tạo order + items, tính total  
- Trả 201 + `Location`; 409 nếu hết hàng; 400 nếu payload sai  
- Không gửi email trong request path  

Chấm: transaction/oversell (5) · validation + status code (3) · async/ct (3) · tách tầng + DTO (3) · test 1 case (3) · async job cho email (3) = /20

## Mock round 2 — System/DB (30 phút)

“Danh sách sản phẩm 500ms, traffic tăng 10×. Bạn làm gì?”

Kỳ vọng nêu theo thứ tự: đo trước (log SQL, APM) → index + projection + paginate → cache-aside Redis + TTL/jitter → tách read model nếu cần → scale instance (nhớ `IMemoryCache` không share) → chỉ tối ưu tiếp sau khi đo lại.

## Mock round 3 — Q&A nhanh (20 phút)

10 câu random từ [full-question-bank.md](../17-interview-qa/full-question-bank.md), mỗi câu ≤90 giây.

## Red flags cần tự tránh

`.Result`/`.Wait()` · trả entity EF · đọc-rồi-ghi khi trừ kho · `catch (Exception) {}` · cache stock · log token · không truyền `ct` · `IRepository<T>` rỗng nghĩa · test viết sau cùng “nếu còn thời gian”.

## Chuẩn bị theo thị trường

| | Nhật (業務) | US/UK |
|---|---|---|
| Nhấn mạnh | quy trình, spec, maintain code cũ, giải thích cẩn thận | design, trade-off, test, performance có số liệu |
| Chuẩn bị thêm | thuật ngữ JP (仕様書, 単体テスト, 結合テスト), .NET Framework legacy | STAR story bằng tiếng Anh, đọc SQL/EF log, nói về scaling |
| Portfolio | tài liệu rõ ràng, comment, ERD | README + test + CI badge + quyết định kiến trúc |

## Portfolio tối thiểu

Repo MiniShop API: README (cách chạy, ERD, quyết định kiến trúc + trade-off), Compose lên được bằng 1 lệnh, ≥5 test, CI xanh, Dockerfile multi-stage, 1 background job.
