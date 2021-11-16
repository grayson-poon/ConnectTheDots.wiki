# Postgres Database Schema

## `users`

| column name       | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | integer   | not null, unique, primary key |
| `email`           | string    | not null, unique, indexed     |
| `password_digest` | string    | not null                      |
| `session_token`   | string    | not null, indexed, unique     |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

* has one `profile`
* has many `connections`
* has many `posts`
* has many `comments`
* index on `first_name`
* index on `last_name`
* index on `email, unique: true`
* index on `session_token, unique: true`


***


## `profiles`

| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, unique, primary key          |
| `first_name`       | string    | not null, indexed                      |
| `last_name`        | string    | not null, indexed                      |
| `pronouns`         | string    |                                        |
| `current_location` | string    | not null                               |
| `headline`         | string    | not null                               |
| `about`            | text      |                                        |
| `profile_picture`  | string    |                                        |
| `user_id`          | integer   | not null, unique, foreign key, indexed |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |

* belongs to `user`
* index on `first_name`
* index on `last_name`
* index on `[:user_id, :id], unique: true`
* `user_id` references `users`


***


## `posts`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `body`            | text      | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* has many `comments`
* `user_id` references `user`
* index on `user_id`


***


## `connections`

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, unique, primary key  |
| `owner_id`         | integer   | not null, indexed, foreign key |
| `connection_id`    | integer   | not null, indexed, foreign key |
| `request_accepted` | boolean   | not null                       |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* belongs to `user`
* index on `owner_id`
* index on `connection_id`
* index on `[:connection_id, :owner_id], unique: true`
* `owner_id` references `users`
* `connection_id` references `users`


***


## `comments`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `body`            | string    | not null                       |
| `commenter_id`    | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* belongs to `post`
* `commenter_id` references `users`
* `post_id` references `posts`
* index on `commenter_id`
* index on `post_id`
