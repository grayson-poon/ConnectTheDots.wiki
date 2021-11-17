## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns all users
* `POST /api/users` - creates a new user
* `GET /api/users/:id` - returns a payload of information about a specific user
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

* `GET /api/users/:id/connections` - returns all connections of a particular user
* `POST /api/users/:id/connections/:connection_id` - creates a connection between two users
* `DELETE /api/users/:id/connections/:connection_id` - deletes a connection between two users

### `comments`

* `GET /api/posts/:id/comments` - returns all comments belonging to a particular post
* `POST /api/comments` - creates a new comment
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment

