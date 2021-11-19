## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns all users
* `POST /api/users` - creates a new user
* `GET /api/users/:id` - returns all of the connections, comments, posts, and the profile belonging to a specific user
* `PATCH /api/users/:id` - edits user information

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `posts`

* `GET /api/posts` - returns all posts from the connected users of the current user
* `POST /api/posts` - creates a new post
* `PATCH /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - deletes a post

### `connections`

* `POST /api/users/:user_id/connections/:id` - creates a connection between two users
* `DELETE /api/users/:user_id/connections/:id` - deletes a connection between two users

### `comments`

* `GET /api/posts/:post_id/comments` - returns all comments belonging to a particular post
* `POST /api/comments` - creates a new comment
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment

