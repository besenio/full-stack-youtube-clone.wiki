# Database Schema

## `users`

| **column name** | **data type** | **details** |
| ------------- |-------------|-----|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session-token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `videos`

| **column name** | **data type** | **details** |
| ------------- |-------------|-----|
| `id` | integer | not null, primary key |
| `uploader_id` | integer | not null, indexed, foreign key |
| `title` | string | not null, indexed |
| `description` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `likes`

| **column name** | **data type** | **details** |
| ------------- |-------------| -----|
| `id` | integer | not null, primary key |
| `liker_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `comments`

| **column name** | **data type** | **details** |
| ------------- |-------------| -----|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
