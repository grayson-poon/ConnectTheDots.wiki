# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* has many `posts`
* has many `connections`
* index on `username, unique: true`
* index on `name`
* index on `email, unique: true`
* index on `session_token, unique: true`

Bonus:
* has many `likes`
* has many `comments`


***


## `posts`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* `user_id` references `users`
* index on `user_id`

Bonus:

* has many `likes`
* has many `comments`


***


## `connections`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `owner_id`        | integer   | not null, foreign key          |
| `connection_id`   | integer   | not null, indexed, foreign key |
| `request_status`  | boolean   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `owner`
* `owner_id` references `users`
* `connection_id` references `users`
* index on `[:owner_id, :connection_id], unique: true`


***

# Bonus

## `likes`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `liker_id`        | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* `liker_id` references `users`
* belongs to `post`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`


***


## `comments`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `commenter_id`    | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* `commenter_id` references `users`

* belongs to `post`
* `post_id` references `posts`

* index on `commenter_id`
* index on `post_id`
