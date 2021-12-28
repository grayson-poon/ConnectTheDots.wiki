## Frontend Routes

* `/` (Auth Route)
  * `Splash`
* `/signup` (Auth Route)
  * `SignupForm`
* `/login` (Auth Route)
  * `LoginForm`
* `/feed` (Protected Route)
  * `TopNavbar`
  * `LeftFeedBox`
  * `PostFeed`
    * `NewPostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `NewCommentForm`
        * `CommentIndex`
          * `CommentIndexItem`
          * `EditCommentForm`
      * `EditPostForm`
  * `RightFeedBox`
* `/user/:userId` (Protected Route)
  * `TopNavbar`
  * `Profile`
    * `EditProfileForm`
  * `ActivitySection`
* `/user/:userId/activity` (Protected Route)
  * `SessionNavbar`
  * `UserPosts`
    * `CommentIndex`
      * `NewCommentForm`
      * `CommentIndexItem`
* `/user/:userId/connections` (Protected Route)
  * `TopNavbar`
  * `ConnectionIndex`
    * `PendingIndexItem`
    * `ConnectionIndexItem`