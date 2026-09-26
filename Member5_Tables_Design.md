# Member 5 — Files, Reviews & Notifications Tables

## 1. Files Table

Stores all files uploaded by users, linked to projects.

| Column | Data Type | Required/Optional | Key / Constraint |
|---|---|---|---|
| id | BIGSERIAL | Required | Primary Key |
| user_id | BIGINT | Required | FK → Users.user_id |
| project_id | BIGINT | Optional | — |
| file_name | VARCHAR(255) | Required | NOT NULL |
| file_path | TEXT | Required | NOT NULL |
| file_type | VARCHAR(50) | Optional | — |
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
| rating | INTEGER | Required | CHECK (1–5) |
| comment | TEXT | Optional | — |
| created_at | TIMESTAMP | Required | DEFAULT NOW() |

### Primary Key
- `id` — auto-incrementing unique identifier for each review.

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
| is_read | BOOLEAN | Optional | DEFAULT FALSE |
| created_at | TIMESTAMP | Required | DEFAULT NOW() |

### Primary Key
- `id` — auto-incrementing unique identifier for each notification.

### Foreign Keys
- `notifications.user_id → Users.user_id` — ON DELETE CASCADE

---

## 4. Notes / Deviations from Base Task

- All three tables use `BIGSERIAL` for the `id` primary key.
- `ON DELETE CASCADE` is applied on all foreign keys.
- `reviews.rating` uses a CHECK constraint `(1–5)`.
- `notifications.is_read` defaults to `FALSE`.
- `uploaded_at` is used instead of `created_at` in the `files` table.
- `file_type` stores the MIME type, such as `image/png`.
