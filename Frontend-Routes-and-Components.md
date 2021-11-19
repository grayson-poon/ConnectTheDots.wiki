## Components

* Root
  * App
    * Top NavBar
    * Left NavBar
    * Right NavBar
    * Main
    * Footer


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
    * `ProfileLink`
  * `NewPostForm`
  * `PostFeed`
    * `CommentsList`
      * `EditCommentForm`
    * `NewCommentForm`
* `/user/:id` (Protected Route)
  * `Navbar`
  * `Profile`
    * `ConnectionsLink`
    * `EditProfileForm` (modal)
  * `RecentActivityLink`
* `/user/:id/recent_activity` (Protected Route)
    * `Navbar`
    * `UserPosts`
      * `EditPostForm`
    * `UserComments`
      * `EditCommentForm`
* `/user/:id/connections` (Protected Route)
  * `Navbar`
  * `ConnectionsList`