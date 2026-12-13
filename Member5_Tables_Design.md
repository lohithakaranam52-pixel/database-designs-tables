# Member 5 — Files, Reviews & Notifications Tables

## 1. Files Table

Stores all files uploaded by users, linked to projects.

| Column | Data Type | Required/Optional | Key / Constraint |
|---|---|---|---|
| id | BIGSERIAL | Required | Primary Key |
| user_id | BIGINT | Required | FK → Users.user_id |
| project_id | BIGINT | Optional | FK → Projects.id |
| file_name | VARCHAR(255) | Required | NOT NULL |
| file_path | TEXT | Required | NOT NULL |
| file_type | VARCHAR(255) | Optional | — |
| uploaded_at | TIMESTAMP | Required | DEFAULT NOW() |

### Primary Key
- `id` — auto-incrementing unique identifier for each file record.

### Foreign Keys
- `files.project_id → Projects.id` — ON DELETE CASCADE
- `files.user_id → Users.user_id` — ON DELETE CASCADE

---

## 2. Reviews Table

Stores ratings and comments left by users for projects.

| Column | Data Type | Required/Optional | Key / Constraint |
|---|---|---|---|
| id | BIGSERIAL | Required | Primary Key |
| project_id | BIGINT | Required | FK → Projects.id |
| user_id | BIGINT | Required | FK → Users.user_id |
| rating | INTEGER | Required | CHECK (rating BETWEEN 1 AND 5) |
| comment | TEXT | Optional | — |
| created_at | TIMESTAMP | Required | DEFAULT NOW() |

### Primary Key

- `id` — auto-incrementing unique identifier for each review.
  
### Other Constraints

- `UNIQUE (project_id, user_id)` — one review per user per project.

### Foreign Keys

- `reviews.project_id → Projects.id` — ON DELETE CASCADE
- `reviews.user_id → Users.user_id` — ON DELETE CASCADE

---

## 3. Notifications Table

Stores in-app notifications sent to users.

| Column | Data Type | Required/Optional | Key / Constraint |
|---|---|---|---|
| id | BIGSERIAL | Required | Primary Key |
| user_id | BIGINT | Required | FK → Users.user_id |
| message | TEXT | Required | NOT NULL |
| is_read | BOOLEAN | Required | NOT NULL, DEFAULT FALSE |
| created_at | TIMESTAMP | Required | DEFAULT NOW() |

### Primary Key
- `id` — auto-incrementing unique identifier for each notification.

### Foreign Keys
- `notifications.user_id → Users.user_id` — ON DELETE CASCADE

---

## 4. Notes / Deviations from Base Task

- All three tables use `BIGSERIAL` for the `id` primary key.
- `ON DELETE CASCADE` is applied on all foreign keys.
- `reviews.rating` uses `CHECK (rating BETWEEN 1 AND 5)`.
- `notifications.is_read` defaults to `FALSE`.
- `uploaded_at` is used instead of `created_at` in the `files` table.
- `file_type` stores the MIME type, such as `image/png`.
- Create `Users` and `Projects` before these three tables.

---

## 5. SQL (PostgreSQL)

```sql
-- Member 5: Files, Reviews, Notifications (PostgreSQL)
-- Run AFTER the users and projects tables have been created.
-- Assumes: users primary key = user_id, projects primary key = id (both BIGINT/BIGSERIAL)

CREATE TABLE files (
    id           BIGSERIAL PRIMARY KEY,
    user_id      BIGINT       NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    project_id   BIGINT       REFERENCES projects(id) ON DELETE CASCADE,
    file_name    VARCHAR(255) NOT NULL,
    file_path    TEXT         NOT NULL,
    file_type    VARCHAR(255),
    uploaded_at  TIMESTAMP    NOT NULL DEFAULT NOW()
);

CREATE TABLE reviews (
    id           BIGSERIAL PRIMARY KEY,
    project_id   BIGINT    NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id      BIGINT    NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    rating       INTEGER   NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment      TEXT,
    created_at   TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (project_id, user_id)
);

CREATE TABLE notifications (
    id           BIGSERIAL PRIMARY KEY,
    user_id      BIGINT    NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    message      TEXT      NOT NULL,
    is_read      BOOLEAN   NOT NULL DEFAULT FALSE,
    created_at   TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Indexes on foreign keys
CREATE INDEX ON files (user_id);
CREATE INDEX ON files (project_id);
CREATE INDEX ON reviews (user_id);
CREATE INDEX ON notifications (user_id);
```
