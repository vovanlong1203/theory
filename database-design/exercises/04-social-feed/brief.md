# Bài 04 — Pulse (Social feed)

> Gần Twitter/X + Instagram: follow graph, đăng bài, feed trang chủ.

**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Lý thuyết:** 04, 05, 07, 09  

---

## Bối cảnh

App mạng xã hội text+ảnh. Feed trang chủ là tính năng đắt nhất về đọc.

## Functional requirements

1. User: username unique, profile.
2. Follow: user A follow B (không follow chính mình); có thể unfollow.
3. Post: text (≤ 500 ký tự), có 0..N ảnh; `created_at`.
4. Like post (1 user 1 like / post); đếm like hiển thị.
5. Comment 1 cấp (không cần nested).
6. **Home feed:** bài của người mình follow, mới nhất trước, paginate.
7. Profile feed: bài của 1 user.

## Quy mô giả định (để buộc bạn nghĩ scale)

- 1M users, celebrity 10M followers.
- Read feed >> write post.
- Latency feed < 300ms mục tiêu p95 (thiết kế hướng tới, chưa implement).

## Bạn phải chọn và biện minh

**Fan-out on write** vs **fan-out on read** vs hybrid:

- Write: khi post, đẩy vào inbox feed của followers.
- Read: khi mở app, query posts từ following list.

Nêu rõ schema cho lựa chọn của bạn (có thể có bảng `timeline_entries`).

## Queries

1. Home feed page (cursor theo `created_at, id`).
2. Số follower / following.
3. Người like một post (mới nhất).
4. Bài trending đơn giản (like_count trong 24h) — optional.

## Deliverables

- Schema SQL (phần xã hội có thể kết hợp Redis/Cassandra trong phần scale notes).
- Giải thích celebrity problem.
- Chỗ nào denormalize `like_count`.

## Đáp án

[`solution.md`](./solution.md)
