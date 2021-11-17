## Components

* Root
  * App
    * Top NavBar
    * Left NavBar
    * Right NavBar
    * Main
    * Footer


***


## Auth Routes (accessible if not logged in)

* `/signup`
  * `SignupForm`
* `/login`
  * `LoginForm`

***


## Protected Routes (accessible if logged in)

* `/feed`
  * `Posts`
  * `Comments`
* `/comments/new`
  * `NewCommentForm`
* `/user/:id`
  * `Profile`
* `/user/:id/connections`
  * `Connections`
* `/user/:id/edit`
  * `EditProfileForm`
* `/posts/new`
  * `NewPostForm`
* `/posts/:id/edit`
  * `EditPostForm`
* `/logout`
  * `LogoutButton`