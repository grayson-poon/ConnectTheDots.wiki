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



***


## Protected Routes (accessible if logged in)

* `/` (Auth Route)
  * `Splash`
* `/signup` (Auth Route)
  * `SignupForm`
* `/login` (Auth Route)
  * `LoginForm`
* `/feed` (Protected Route)
  * `Navbar`
    * `HomeLink`
    * `ConnectionsLink`
      * `ConnectionsList`
    * `ProfileLink`
  * `PostFeed`
    * `CommentsList`
      * `EditCommentForm`
    * `NewCommentForm`
  * `NewPostForm`
* `/user/:id` (Protected Route)
  * `Profile`
    * `ConnectionsLink`
      * `ConnectionsList`
    * `EditProfileForm` 
  * `* `/posts/:id/edit`
  * `EditPostForm`

* `/logout`
  * `LogoutButton`