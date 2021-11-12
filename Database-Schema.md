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
| body  | string  | not null  |
|  user_id | integer  | not null, indexed, foreign key |
|  created_at | datetime  |  not null |
|  updated_at | datetime  |  not null |

* `user_id` references `users`
* index on `user_id`

## `likes`

| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| liker_id  | integer  | not null, indexed, foreign key  |
| post_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* `liker_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`

A separate index for `liker_id` or `post_id` is not necessary because the first index adds it automatically.

## `comments`

| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| body  | string  | not null  |
| commenter_id  | integer  | not null, indexed, foreign key  |
| post_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* `commenter_id` references `users`
* `post_id` references `posts`
* index on `commenter_id`
* index on `post_id`

## `connections`

| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed, foreign key  |
| connection_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* `user_id` references `users`
* `connection_id` references `users`
* index on `[:user_id, :connection_id], unique: true`

A separate index for `user_id` or `friend_id` is not necessary because the first index adds it automatically.