# Đáp án gợi ý — LearnHub

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  name VARCHAR(150) NOT NULL
);

CREATE TABLE categories (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE,
  slug VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE courses (
  id BIGSERIAL PRIMARY KEY,
  instructor_id BIGINT NOT NULL REFERENCES users(id),
  category_id BIGINT REFERENCES categories(id),
  title VARCHAR(200) NOT NULL,
  slug VARCHAR(220) NOT NULL UNIQUE,
  price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
  status VARCHAR(20) NOT NULL CHECK (status IN ('draft','published','archived')),
  deleted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_courses_category ON courses(category_id)
  WHERE status = 'published' AND deleted_at IS NULL;

CREATE TABLE sections (
  id BIGSERIAL PRIMARY KEY,
  course_id BIGINT NOT NULL REFERENCES courses(id),
  title VARCHAR(200) NOT NULL,
  sort_order INT NOT NULL,
  UNIQUE (course_id, sort_order)
);

CREATE TABLE lessons (
  id BIGSERIAL PRIMARY KEY,
  section_id BIGINT NOT NULL REFERENCES sections(id),
  title VARCHAR(200) NOT NULL,
  video_url TEXT,
  duration_seconds INT NOT NULL CHECK (duration_seconds >= 0),
  is_preview BOOLEAN NOT NULL DEFAULT false,
  sort_order INT NOT NULL,
  UNIQUE (section_id, sort_order)
);

CREATE TABLE enrollments (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  course_id BIGINT NOT NULL REFERENCES courses(id),
  paid_price DECIMAL(12,2) NOT NULL,
  enrolled_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (user_id, course_id)
);
CREATE INDEX idx_enrollments_user ON enrollments(user_id, enrolled_at DESC);

CREATE TABLE lesson_progress (
  user_id BIGINT NOT NULL REFERENCES users(id),
  lesson_id BIGINT NOT NULL REFERENCES lessons(id),
  watched_seconds INT NOT NULL DEFAULT 0,
  completed_at TIMESTAMPTZ,
  last_watched_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, lesson_id)
);
CREATE INDEX idx_progress_user_last ON lesson_progress(user_id, last_watched_at DESC);

CREATE TABLE reviews (
  user_id BIGINT NOT NULL REFERENCES users(id),
  course_id BIGINT NOT NULL REFERENCES courses(id),
  rating SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  comment TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, course_id)
);
```

## % hoàn thành

```text
% = số lessons (không tính preview-only nếu muốn) có completed_at
    / tổng lessons trong course
    * 100
```

Có thể denormalize `enrollments.completed_lessons` + `courses.lesson_count` cập nhật khi progress đổi — tối ưu đọc dashboard.

## Continue learning

```sql
SELECT e.*, lp.lesson_id, lp.last_watched_at
FROM enrollments e
JOIN lesson_progress lp ON lp.user_id = e.user_id
JOIN lessons l ON l.id = lp.lesson_id
JOIN sections s ON s.id = l.section_id AND s.course_id = e.course_id
WHERE e.user_id = ?
ORDER BY lp.last_watched_at DESC
LIMIT 10;
```

## Authorization tiến độ

App check: tồn tại enrollment **hoặc** `lessons.is_preview` trước khi upsert `lesson_progress`.
