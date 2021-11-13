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
* has many `experiences`
* has many `educations`
* has many `connections`
* has many `posts`
* has many `comments`
* index on `first_name`
* index on `last_name`
* index on `email, unique: true`
* index on `session_token, unique: true`

Bonus:

* has many `likes`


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
| `user_id`          | integer   | not null, unique, foreign key, indexed |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |

* belongs to `user`
* has many `educations`
* has many `experiences`
* index on `first_name`
* index on `last_name`
* index on `[:user_id, :id], unique: true`
* `user_id` references `users`


***


## `experiences`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, unique, primary key  |
| `title`             | string    | not null                       |
| `company`           | string    | not null                       |
| `location`          | string    | not null                       |
| `employment_status` | boolean   | not null                       |
| `description`       | text      |                                |
| `start_date`        | string    | not null                       |
| `end_date`          | string    | not null                       |
| `user_id`           | integer   | not null, indexed, foreign key |
| `profile_id`        | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* belongs to `user`
* belongs to `profile`
* index on `user_id`
* index on `profile_id`
* `user_id` references `users`
* `profile_id` references `profiles`


***


## `educations`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, unique, primary key  |
| `school`     | string    | not null                       |
| `degree`     | string    | not null                       |
| `field`      | string    | not null                       |
| `start_date` | string    | not null                       |
| `end_date`   | string    | not null                       |
| `activities` | text      |                                |
| `user_id`    | integer   | not null, indexed, foreign key |
| `profile_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* belongs to `user`
* belongs to `profile`
* index on `user_id`
* index on `profile_id`
* `user_id` references `users`
* `profile_id` references `profiles`


***


## `posts`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `body`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* has many `comments`
* `user_id` references `users`
* index on `user_id`

Bonus:

* has many `likes`


***


## `connections`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `user_id`         | integer   | not null, indexed, foreign key |
| `connection_id`   | integer   | not null, indexed, foreign key |
| `request_status`  | boolean   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* index on `user_id`
* index on `connection_id`
* index on `[:connection_id, :user_id], unique: true`
* `user_id` references `users`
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

Bonus:

* has many `likes`


***


## Bonus

## `likes`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, unique, primary key  |
| `liker_id`        | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* belongs to `user`
* belongs to `post`
* `liker_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`
