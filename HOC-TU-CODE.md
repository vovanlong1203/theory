# Nguyên tắc học — Tự code mới hiểu sâu

> AI viết code giúp **nhanh**.  
> Bạn tự giải quyết vấn đề mới **giữ việc / lên mid**.

Khi AI phổ biến, doanh nghiệp vẫn trả tiền cho người:

1. Hiểu bài toán  
2. Chia nhỏ & thiết kế  
3. Biết code AI sai chỗ nào  
4. Sửa, test, chịu trách nhiệm  

Copy solution / dán ChatGPT ngay = chỉ luyện “đọc”, không luyện “giải”.

---

## Quy trình bắt buộc mỗi bài tập

```text
1. Đọc brief — viết 3–5 gạch đầu dòng kế hoạch (không code)
2. Tự code đến khi chạy được HOẶC kẹt ≥ 25–40 phút
3. Nếu kẹt: xem HINT trong brief (nếu có), không mở solution
4. Tự sửa / chạy lại
5. Mới mở solution.md — đối chiếu, không copy nguyên
6. Viết vào my-answer.md: mình khác gì / sai gì / bài học 3 dòng
```

**Cấm khi đang làm bài:**

- Mở `solution.md` trước khi có bản tự làm (dù xấu)  
- Prompt AI: “làm giúp bài X đầy đủ”  
- Copy-paste solution rồi bảo đã xong  

**Được dùng AI như đồng nghiệp sau khi đã có draft:**

- “Giải thích vì sao đoạn này re-render”  
- “Race condition mình xử lý thế này đúng chưa?”  
- “Refactor tên biến rõ hơn — giữ nguyên logic của tôi”  

---

## Checklist “hiểu sâu” (tick mới tính xong bài)

- [ ] Giải thích được **vì sao** làm vậy (không chỉ “chạy được”)  
- [ ] Biết **chỗ dễ sai** (mutate state, thiếu key, thiếu abort, `"use client"` sai chỗ…)  
- [ ] Đổi được 1 requirement nhỏ mà không nhìn lại solution  
- [ ] Viết được 3 dòng “lần sau mình sẽ…” trong `my-answer.md`  

---

## Khi nào xem solution là đúng

| Tình huống | Hành động |
|------------|-----------|
| Chưa viết gì | Không xem |
| Đang kẹt syntax 5 phút | Tra docs / lỗi TypeScript — OK |
| Kẹt ý tưởng > 40 phút đã thử 2 hướng | Xem **1 phần** solution (không cả file) |
| Đã có app chạy | Đối chiếu toàn bộ + cải thiện |
| Sắp PV / ôn | Làm lại bài **không nhìn** solution |

---

## Luyện chống lệ thuộc AI (2 lần/tuần)

1. Chọn 1 bài đã làm  
2. Xóa code  
3. Làm lại trong giới hạn thời gian (25–45 phút) **offline AI** nếu được  
4. Chỉ mở solution để chấm  

Đây là cách giữ khả năng **giải quyết vấn đề** khi AI sinh code giúp người khác.

---

## Áp dụng trong repo này

| Thư mục | Bài tập |
|---------|---------|
| [database-design/exercises](./database-design/exercises/) | Schema — tự vẽ/SQL trước |
| [react-next/exercises](./react-next/exercises/) | UI — tự code Vite/Next trước |
| [docker/exercises](./docker/exercises/) | Docker — tự gõ lệnh/viết YAML trước |
| [devops/exercises](./devops/exercises/) | CI/K8s — tự viết workflow/manifest trước |
| [redis-messaging/exercises](./redis-messaging/exercises/) | Redis/Queue/Kafka — tự code worker trước |
| [backend-csharp/exercises](./backend-csharp/exercises/) | .NET — tự viết API/EF/test trước |
| [backend-nodejs/exercises](./backend-nodejs/exercises/) | Node — tự viết Express/Nest/Prisma trước |
| [backend-java/exercises](./backend-java/exercises/) | Java — tự viết Spring/JPA/test trước |
| [system-design/exercises](./system-design/exercises/) | Design — tự vẽ/timer trước |
| [observability/exercises](./observability/exercises/) | Observability — tự làm log/alert trước |

Template: luôn có mục **“Đã tự làm trước khi xem đáp án”**.
