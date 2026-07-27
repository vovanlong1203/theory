# Bài 07 — Batch theo chunk + resume

**Độ khó:** ★★☆ · **Thời gian:** 45–75 phút · **Lý thuyết:** 10  

## Yêu cầu

1. Nguồn: id `1…10000` (không cần file CSV thật nếu loop; hoặc generate CSV).  
2. Mỗi vòng xử lý **CHUNK = 500** id `> cursor`.  
3. Lưu cursor vào file `.cursor` (hoặc Redis key).  
4. **Resume:** dừng giữa chừng (Ctrl+C sau vài chunk), chạy lại — tiếp tục từ cursor, không làm lại từ 0.  
5. Không `Array(10000)` load nếu bạn giả SQL — dùng `WHERE id > ? LIMIT 500`.  
6. `my-answer.md`: 3 lý do dùng chunk.

## Acceptance

- [ ] Chạy hết 10k  
- [ ] Demo resume 1 lần  
- [ ] Trả lời vì sao chunk  

[`solution.md`](./solution.md)
