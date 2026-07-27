# Bài 08 — Threadly (Chat / Messaging)

> Gần Slack / Messenger: DM, channel, tin nhắn, đã đọc, realtime.

**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Lý thuyết:** 05, 07, 09  

---

## Bối cảnh

App chat cho team nhỏ → có thể lớn. Message write nhiều; đọc theo conversation page.

## Functional requirements

1. `conversations`: loại `direct` | `group` | `channel`.
2. `conversation_members`: user tham gia, `joined_at`, `role` (owner/member).
3. DM: đúng 2 members; **không tạo trùng** cặp user (A,B) và (B,A).
4. `messages`: sender, conversation, body, `created_at`; hỗ trợ soft delete / edit (`edited_at`, `body`).
5. Attachments (file URL) 0..N / message.
6. Read state: user đã đọc tới message nào / timestamp nào trong conversation.
7. Unread count cho mỗi membership (denormalize OK nếu giải thích).
8. Optional: reactions (emoji) N:N user–message.

## Access patterns

1. List conversations của tôi sort theo tin mới nhất.
2. Load messages của conversation (cursor trước `id`/`created_at`), page 50.
3. Đánh dấu đã đọc.
4. Search message trong 1 workspace/conversation (ghi chú: có thể dùng search engine sau).

## Scale

- 100 msg/s peak trong tương lai.
- Message cũ ít đọc → nêu partition theo thời gian hoặc lưu cold storage.

## Câu hỏi bắt buộc

1. PK message: `BIGSERIAL` vs snowflake/ULID?  
2. Unread tính thế nào khi có 1M messages?  
3. Postgres có đủ không hay cần thêm gì cho fanout realtime?

## Đáp án

[`solution.md`](./solution.md)
