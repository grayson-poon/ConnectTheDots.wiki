# Postgres Database Schema

## `users`

| column name        | data type | details                       |
|--------------------|-----------|-------------------------------|
| `id`               | integer   | not null, unique, primary key |
| `email`            | string    | not null, unique, indexed     |
| `password_digest`  | string    | not null                      |
| `session_token`    | string    | not null, indexed, unique     |
| `first_name`       | string    | not null, indexed             |
| `last_name`        | string    | not null, indexed             |
| `pronouns`         | string    |                               |
| `current_location` | string    | not null                      |
| `headline`         | string    | not null                      |
| `about`            | text      |                               |
| `created_at`       | datetime  | not null                      |
| `updated_at`       | datetime  | not null                      |

Associations:
* has one attached `photo`
* has many `posts`
* has many `comments`
* has many `connections`, -> { where request_accepted: true }
* has many `pending`, -> { where request_accepted: false }
* has many `connected_users`
* has many `pending_users`
* has many `posts_commented_on`

Column Indexes:
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `first_name`
* index on `last_name`


***


## `posts`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `body`            | text      | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

Associations:
* belongs to `user`
* has one attached `photo`
* has many `comments`
* has many `commented_users`

Column Indexes:
* index on `user_id`

Foreign Keys:
* `user_id` references `user`


***


## `connections`

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, unique, primary key  |
| `user_id`          | integer   | not null, indexed, foreign key |
| `connection_id`    | integer   | not null, indexed, foreign key |
| `request_accepted` | boolean   | not null                       |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

Associations:
* belongs to `user`
* belongs to `connection`

Column Indexes:
* index on `user_id`
* index on `connection_id`
* index on `[:connection_id, :user_id], unique: true`

Foreign Keys:
* `user_id` references `users`
* `connection_id` references `users`


***


## `comments`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `body`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


Associations:
* belongs to `user`
* belongs to `post`

Column Indexes:
* index on `user_id`
* index on `post_id`

Foreign Keys:
* `user_id` references `users`
* `post_id` references `posts`