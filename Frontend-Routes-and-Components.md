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


## Frontend Routes

* `/` (Auth Route)
  * `Splash`
* `/signup` (Auth Route)
  * `SignupForm`
* `/login` (Auth Route)
  * `LoginForm`
* `/feed` (Protected Route)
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
  * `NewPostForm`
  * `PostFeed`
    * `CommentsList`
      * `EditCommentForm`
    * `NewCommentForm`
* `/user/:id` (Protected Route)
  * `TopNavbar`
    * `HomeLink`
    * `ConnectionsLink`
    * `ProfileLink`
  * `Profile`
    * `ConnectionsLink`
    * `EditProfileForm` (modal)
  * `RecentActivityLink`
* `/user/:id/recent_activity` (Protected Route)
  * `TopNavbar`
    * `HomeLink`
    * `ConnectionsLink`
    * `ProfileLink`
  * `UserPosts`
    * `EditPostForm`
  * `UserComments`
    * `EditCommentForm`
* `/user/:id/connections` (Protected Route)
  * `TopNavbar`
    * `HomeLink`
    * `ConnectionsLink`
    * `ProfileLink`
  * `ConnectionsList`