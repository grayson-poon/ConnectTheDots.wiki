## Frontend Routes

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
    * `Post`
      * `CommentsList`
        * `EditCommentForm`
      * `NewCommentForm`
    * `EditPostForm`
* `/user/:userId` (Protected Route)
  * `TopNavbar`
  * `Profile`
    * `EditProfileForm`
  * `RecentActivity`
* `/user/:userId/recent_activity` (Protected Route)
  * `TopNavbar`
  * `UserPosts`
    * `EditPostForm`
    * `UserComments`
      * `EditCommentForm`
* `/user/:userId/connections` (Protected Route)
  * `TopNavbar`
  * `ConnectionsList`
    * `ConnectionsListItem`