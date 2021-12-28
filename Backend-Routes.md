## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `users`

* `GET /api/users` - returns all users
* `POST /api/users` - creates a new user
* `GET /api/users/:id` - returns the profile belonging to a specific user
* `PATCH /api/users/:id` - edits user information

### `posts`

* `GET /api/posts` - returns all of the posts from the connected users of the current user
* `POST /api/posts` - creates a new post
* `PATCH /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - deletes a post
* `GET /api/users/:user_id/activity` - returns all of the posts created by a user and all of the posts that user has commented on

### `connections`

* `POST /api/connections/:id` - creates a connection request or accepts a connection invite
* `DELETE /api/connections/:id` - deletes a connection between two users
* `GET /api/users/:user_id/connections` - returns all of the connections of a particular user

### `comments`

* `POST /api/comments` - creates a new comment
* `GET /api/comments/:id` - returns a single comment
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment
* `GET /api/posts/:post_id/comments` - returns all comments belonging to a particular post