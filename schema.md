# Postgres Database Schema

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
| `video_id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `comments` | string | not null |
| `likes` | string | not null |

## `likes`

| **column name** | **data type** | **details** |
| ------------- |-------------| -----|
| `liker_id` | integer | not null, primary key |
| `video_id` | integer | not null, indexed, foreign key |

## `comments`

| **column name** | **data type** | **details** |
| ------------- |-------------| -----|
| `liker_id` | integer | not null, primary key |
| `video_id` | integer | not null, indexed, foreign key |