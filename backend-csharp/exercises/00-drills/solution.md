# Đáp án 00

1. **SDK** = build tools + CLI + compiler (dev). **Runtime** = chỉ phần chạy app. Image runtime (`aspnet`) không cần compiler → nhỏ hơn, ít bề mặt tấn công.
2. `double` là dấu phẩy động nhị phân → không biểu diễn chính xác 0.1; cộng dồn sai số tiền. `decimal` chính xác thập phân (28–29 digit), chuẩn cho tiền/kế toán. DB: `numeric(18,2)`.
3. `record` cho DTO: immutable, so sánh theo giá trị, cú pháp ngắn, có `with`. `class` khi cần mutable/identity (entity).
4. `await` nhả thread khi chờ I/O → thread pool phục vụ request khác → **throughput** cao hơn. Một request **không** nhanh hơn (đôi khi chậm hơn chút do overhead).
5. `DbContext` = **Scoped** (1 per request): có change tracker theo đơn vị công việc, không thread-safe. Singleton giữ nó → captive dependency, data bẩn/lỗi concurrency.
6. Entity rò rỉ field nội bộ (hash, cột kỹ thuật), navigation gây vòng lặp khi serialize + over-fetch, và đổi schema DB là phá contract API. Dùng DTO record + projection.
