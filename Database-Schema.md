# Postgres Database Schema

## `users`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  |  not null, primary key |
|  `username` |  string |  not null, indexed, unique |
|  `email` |  string | not null, indexed, unique  |
|  `password_digest` |  string |  not null |
|  `session_token` |  string |  not null, indexed, unique |
|  `created_at` |  datetime |  not null |
|  `updated_at` |  datetime |  not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`

| column name  | data type  | details  |
|---|---|---|
| id | integer  | not null, primary key  |
|  user_id | integer  | not null, indexed, foreign key |
|  post_id | integer  | not null, indexed, foreign key |
|  created_at | datetime  |  not null |
|  updated_at | datetime  |  not null |

* `author_id` references `users`
* index on `author_id`

## `likes`

| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed, foreign key  |
| post_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`

A separate index for `post_id` or `user_id` is not necessary because the first index adds it automatically.