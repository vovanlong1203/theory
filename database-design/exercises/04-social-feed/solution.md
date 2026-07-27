# Đáp án gợi ý — Pulse Social

## Chiến lược feed khuyến nghị

**Hybrid:**

- User thường (< N followers, ví dụ 10k): **fan-out on write** vào `timeline_entries`.
- Celebrity: **fan-out on read** (pull) khi viewer mở feed — không ghi 10M hàng mỗi tweet.

## Schema lõi (Postgres cho graph + posts; timeline có thể Postgres lúc đầu)

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  display_name VARCHAR(100) NOT NULL,
  bio TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE follows (
  follower_id BIGINT NOT NULL REFERENCES users(id),
  followee_id BIGINT NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (follower_id, followee_id),
  CHECK (follower_id <> followee_id)
);
CREATE INDEX idx_follows_followee ON follows(followee_id); -- đếm/list followers

CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  author_id BIGINT NOT NULL REFERENCES users(id),
  body VARCHAR(500) NOT NULL,
  like_count INT NOT NULL DEFAULT 0 CHECK (like_count >= 0),
  comment_count INT NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_posts_author_created ON posts(author_id, created_at DESC, id DESC);

CREATE TABLE post_images (
  id BIGSERIAL PRIMARY KEY,
  post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  sort_order INT NOT NULL DEFAULT 0
);

CREATE TABLE likes (
  user_id BIGINT NOT NULL REFERENCES users(id),
  post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, post_id)
);
CREATE INDEX idx_likes_post_created ON likes(post_id, created_at DESC);

CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  author_id BIGINT NOT NULL REFERENCES users(id),
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_comments_post ON comments(post_id, created_at);

-- Fan-out on write inbox
CREATE TABLE timeline_entries (
  user_id BIGINT NOT NULL REFERENCES users(id),  -- viewer
  post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  author_id BIGINT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,               -- copy từ post để sort
  PRIMARY KEY (user_id, post_id)
);
CREATE INDEX idx_timeline_feed ON timeline_entries(user_id, created_at DESC, post_id DESC);
```

## Like + counter

```text
BEGIN
  INSERT INTO likes …  -- PK chặn like 2 lần
  UPDATE posts SET like_count = like_count + 1 WHERE id = ?
COMMIT
```

Denormalize `like_count` để không `COUNT(*)` mỗi lần render.

## Celebrity problem

Khi user có 10M followers, fan-out write = 10M inserts/post → không khả thi.

- Đánh dấu `users.is_celebrity` hoặc theo `follower_count`.
- Post của họ **không** đẩy inbox; khi load feed: lấy timeline inbox + UNION pull posts từ celebrity đang follow + merge sort.

## Scale notes

| Thành phần | Hướng |
|------------|-------|
| follows / posts | Postgres hoặc graph tách |
| timeline_entries | Cassandra / Redis list khi write cực lớn |
| media | Object storage (S3), DB chỉ lưu URL |
| feed cache | Redis per user recent page |

## Trade-off

Fan-out write: đọc nhanh, ghi đắt, storage lớn.  
Fan-out read: ghi rẻ, đọc đắt (join/filter nhiều following).  
Hybrid = production realism.
