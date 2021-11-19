## Navbar Components

* `TopNavbar`
  * `HomeLink`
  * `ConnectionsLink`
  * `ProfileLink`
* `LeftNavbar`
  * `ProfileLink`
  * `ConnectionsCount`
* `RightNavbar`
  * `Navlinks`
  * `TechnologiesList`


***


## Frontend Routes (accessible if logged in)

* `/` (Auth Route)
  * `Splash`
* `/signup` (Auth Route)
  * `SignupForm`
* `/login` (Auth Route)
  * `LoginForm`
* `/feed` (Protected Route)
  * `TopNavbar`
  * `LeftNavbar`
  * `RightNavbar`
  * `NewPostForm`
  * `PostFeed`
    * `CommentsList`
      * `EditCommentForm`
    * `NewCommentForm`
* `/user/:id` (Protected Route)
  * `TopNavbar`
  * `Profile`
    * `ConnectionsLink`
    * `EditProfileForm` (modal)
  * `RecentActivityLink`
* `/user/:id/recent_activity` (Protected Route)
    * `TopNavbar`
    * `UserPosts`
      * `EditPostForm`
    * `UserComments`
      * `EditCommentForm`
* `/user/:id/connections` (Protected Route)
  * `TopNavbar`
  * `ConnectionsList`