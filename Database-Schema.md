# Postgres Database Schema

## `users`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  |  not null, primary key |
|  `username` |  string |  not null, indexed, unique |
| `name` | string | not null, indexed |
|  `email` |  string | not null, indexed, unique  |
|  `password_digest` |  string |  not null |
|  `session_token` |  string |  not null, indexed, unique |
|  `created_at` |  datetime |  not null |
|  `updated_at` |  datetime |  not null |

* each user has many connections
* index on `username, unique: true`
* index on `name`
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

* each post belongs to a user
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

* each like belongs to a user
* `liker_id` references `users`
* each like belongs to a post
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

* each comment belongs to a user
* `commenter_id` references `users`
* each comment belongs to a post
* `post_id` references `posts`
* index on `commenter_id`
* index on `post_id`

## `connections`

| column name  | data type  | details  |
|---|---|---|
| owner_id  | integer  | not null, indexed, foreign key  |
| connection_id  | integer  | not null, indexed, foreign key  |
| request_status | boolean | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* each connection belongs to an owner
* `owner_id` references `users`
* each connection belongs to a connected user
* `connection_id` references `users`
* index on `[:owner_id, :connection_id], unique: true`

A separate index for `user_id` or `friend_id` is not necessary because the first index adds it automatically.