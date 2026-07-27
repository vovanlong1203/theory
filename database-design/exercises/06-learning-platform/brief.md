# Bài 06 — LearnHub (Nền tảng học online)

> Gần Udemy / Coursera: khóa học, chương bài, đăng ký, tiến độ xem video.

**Độ khó:** ★★☆  
**Thời gian:** 75–100 phút  
**Lý thuyết:** 03, 04, 08  

---

## Bối cảnh

MVP marketplace học online. Giảng viên đăng khóa; học viên mua và học.

## Functional requirements

1. `instructors` (có thể là role trên users) đăng `courses`: title, slug, giá, status (`draft`/`published`).
2. Course có nhiều `sections`; mỗi section nhiều `lessons` (video URL, duration_seconds, sort_order).
3. Lesson có thể `is_preview` (xem thử không cần mua).
4. `enrollments`: user mua/đăng ký course; lưu giá đã trả (snapshot), `enrolled_at`.
5. Tiến độ: `lesson_progress` (user, lesson, watched_seconds, completed_at).
6. Đánh giá: 1 user 1 review / course (rating 1–5 + comment).
7. Quiz đơn giản (optional nâng cao): câu hỏi nhiều lựa chọn gắn lesson — làm nếu còn thời gian.

## Queries thật UI

1. Trang course detail: sections + lessons (đúng thứ tự).
2. “Continue learning”: enrollment chưa xong, lesson gần học nhất.
3. % hoàn thành course của user.
4. Course published tìm theo category (thêm entity category nếu cần).

## Ràng buộc

- Không enroll 2 lần cùng course (trừ khi bạn thiết kế repurchase — phải nói rõ).
- Progress chỉ hợp lệ nếu đã enroll **hoặc** lesson preview.
- Xóa soft course đã có học viên — không hard delete.

## Deliverables

Template + công thức tính % progress từ schema.

## Đáp án

[`solution.md`](./solution.md)
