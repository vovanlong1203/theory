# Đáp án gợi ý — Threadly

```sql
CREATE TABLE conversations (
  id BIGSERIAL PRIMARY KEY,
  type VARCHAR(20) NOT NULL CHECK (type IN ('direct','group','channel')),
  title VARCHAR(200), -- null với direct
  last_message_at TIMESTAMPTZ,
  last_message_preview VARCHAR(200),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE conversation_members (
  conversation_id BIGINT NOT NULL REFERENCES conversations(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  role VARCHAR(20) NOT NULL DEFAULT 'member',
  joined_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  last_read_message_id BIGINT,          -- hoặc last_read_at
  unread_count INT NOT NULL DEFAULT 0,
  PRIMARY KEY (conversation_id, user_id)
);
CREATE INDEX idx_members_user ON conversation_members(user_id, conversation_id);

-- Chống trùng DM: cặp user canonical
CREATE TABLE direct_pairs (
  user_low BIGINT NOT NULL REFERENCES users(id),
  user_high BIGINT NOT NULL REFERENCES users(id),
  conversation_id BIGINT NOT NULL UNIQUE REFERENCES conversations(id),
  PRIMARY KEY (user_low, user_high),
  CHECK (user_low < user_high)
);

CREATE TABLE messages (
  id BIGSERIAL PRIMARY KEY, -- MVP; scale lớn cân nhắc ULID/snowflake
  conversation_id BIGINT NOT NULL REFERENCES conversations(id),
  sender_id BIGINT NOT NULL REFERENCES users(id),
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  edited_at TIMESTAMPTZ,
  deleted_at TIMESTAMPTZ
);
CREATE INDEX idx_messages_conv_cursor
  ON messages(conversation_id, created_at DESC, id DESC);

CREATE TABLE message_attachments (
  id BIGSERIAL PRIMARY KEY,
  message_id BIGINT NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  content_type VARCHAR(100),
  size_bytes BIGINT
);

CREATE TABLE message_reactions (
  message_id BIGINT NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  user_id BIGINT NOT NULL REFERENCES users(id),
  emoji VARCHAR(32) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (message_id, user_id, emoji)
);
```

## Gửi message (transaction ngắn)

```text
BEGIN
  INSERT messages
  UPDATE conversations SET last_message_at, preview
  UPDATE conversation_members
    SET unread_count = unread_count + 1
    WHERE conversation_id=? AND user_id <> sender
COMMIT
-- Publish realtime qua Redis Pub/Sub / WS service (không chờ DB fanout từng socket trong request)
```

## Unread

Không đếm bằng `COUNT messages WHERE id > last_read` mỗi lần list (đắt).  
Giữ `unread_count` trên membership; khi đọc:

```text
SET unread_count = 0, last_read_message_id = :latest
```

## Trả lời câu hỏi

1. `BIGSERIAL` đủ MVP single-primary. Multi-writer / client-generated id → **ULID/UUID v7 hoặc snowflake**.  
2. Unread = counter denormalize, không scan full history.  
3. Postgres lưu nguồn sự thật; **WebSocket service + Redis** cho push realtime; search → OpenSearch khi cần.

## Scale messages

Partition `messages` theo range `created_at` (tháng) khi bảng phình; archive cold sang object storage + metadata.
