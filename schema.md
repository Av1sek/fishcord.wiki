# Postgres Database Schema

## `users`

| users             | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `session_token, unique: true`
- `has_many messages`
- `has_many servers`

## `messages`

| messages     | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- index on `user_id`
- `belongs_to user`

## `servers`

| servers      | data type | details                        |
| :----------- | :-------: | :--------------------          |
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- index on `user_id`
- `belongs_to user`
