# Postgres Database Schema

## `users`

| users             | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `tag`             |  string   | not null                  |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many messages`
- `has_many servers`

## `messages`

| messages     | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `channel_id` |  integer  | not null, indexed, foreign key |
| `content`    | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `user_id` references `channel`
- index on `user_id`
- `belongs_to user`

## `servers`

| servers      | data type | details                        |
| :----------- | :-------: | :--------------------          |
| `id`         |  integer  | not null, primary key          |
| `name`       |  string   | not null                       |
| `owner_id`   |  integer  | not null, foreign_key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- index on `user_id`
- `belongs_to owner`
- `has many users`

## `channels`

| channels     | data type | details                        |
| :----------- | :-------: | :--------------------          |
| `id`         |  integer  | not null, primary key          |
| `server_id`  |  integer  | not null, foreign_key          |
| `name`       |  string   | not null                       |
| `user_id`    |  integer  | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `server_id` references `servers`
- `user_id` references `users`
- index on `user_id`
- `belongs_to server`
- `has many users`
