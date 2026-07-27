# Bài 03 — Async lab

**★★☆** · 60–90 phút · Lý thuyết 05

## Yêu cầu

1. 3 hàm giả I/O: `Task<string> GetUserAsync(ct)`, `GetOrdersAsync(ct)`, `GetRecommendationsAsync(ct)` — mỗi hàm `await Task.Delay(1000, ct)`.  
2. **Tuần tự:** await lần lượt, đo bằng `Stopwatch` → ~3s.  
3. **Song song:** `Task.WhenAll` → ~1s. In cả hai số.  
4. **Cancel:** `CancellationTokenSource` `CancelAfter(500)` → bắt `OperationCanceledException`, in thông báo.  
5. **Timeout riêng:** linked token với timeout 300ms cho 1 hàm.  
6. **Giới hạn concurrency:** 10 việc, chỉ 3 chạy cùng lúc (`SemaphoreSlim`), in thời điểm bắt đầu/kết thúc từng việc.  
7. Trong `my-answer.md`:  
   - Vì sao `.Result` xấu (thử viết rồi bỏ, ghi lại lý do)  
   - Vì sao **không** dùng `Task.WhenAll` với cùng một `DbContext`

## Acceptance

- [ ] Thấy rõ 3s → 1s  
- [ ] Cancel hoạt động, không crash  
- [ ] Semaphore giới hạn đúng 3  
- [ ] Mọi hàm async đều nhận `CancellationToken`  

[`solution.md`](./solution.md)
