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

* `/`
  * `Splash`
* `/feed`
  * `Posts`
  * `Comments`
* `/comments/new`
  * `NewCommentForm`
* `/comments/:id/edit`
  * `EditCommentForm`
* `/user/:id`
  * `Profile`
* `/user/:id/edit`
  * `EditProfileForm`
* `/user/:id/connections`
  * `Connections`
* `/posts/new`
  * `NewPostForm`
* `/posts/:id/edit`
  * `EditPostForm`
* `/logout`
  * `LogoutButton`