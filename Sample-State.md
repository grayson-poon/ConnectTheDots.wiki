``` Javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "Spider",
        last_name: "Man",
        pronouns: "he/him/his",
        location: "New York City, New York",
        headline: "Web-slinging Hero",
        about: "about",
        connected_ids: [2, 3],
        pendingIds: [4, 5, 6],
      },
      2: {
        id: 2,
        first_name: "Hoi",
        last_name: "Yah",
        pronouns: null,
        location: "San Francisco, California",
        headline: "CEO @ Google",
        about: null,
        connected_ids: [1, 3],
        pendingIds: [5],
      },
      3: {
        id: 3,
        first_name: "Full",
        last_name: "Stack",
        pronouns: "she/her/hers",
        location: "Irvine, California",
        headline: "Professor at UC Irvine",
        about: "about",
        connected_ids: [1, 2],
        pendingIds: [5, 6],
      },
    },
    posts: {
      1: {
        id: 1,
        body: "body",
        user_id: 1,
        commentIds: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
        created_at: datetime,
      },
      2: {
        id: 2,
        body: "body",
        user_id: 1,
        commentIds: [11, 12, 13, 14, 15, 16],
        created_at: datetime,
      },
      3: {
        id: 3,
        body: "body",
        user_id: 3,
        commentIds: [17, 25, 30, 33],
        created_at: datetime,
      },
    },
    comments: {
      1: {
        id: 1,
        body: "body",
        commenter_id: 2,
        post_id: 1,
        created_at: datetime,
      },
      2: {
        id: 2,
        body: "body",
        commenter_id: 2,
        post_id: 3,
        created_at: datetime,
      },
      3: {
        id: 3,
        body: "body",
        commenter_id: 1,
        post_id: 3,
        created_at: datetime,
      },
    },
  },
  errors: {
    login: ["Invalid login credentials. Please try again."],
    createUser: [
      "Password must be longer than 6 characters",
      "Email and password cannot be blank",
    ],
    createPost: [
      "Post cannot be longer then 1500 characters",
      "Post cannot be blank",
    ],
    createComment: [
      "Comment cannot be longer than 250 characters",
      "Comment cannot be blank",
    ],
    editProfile: [
      "Field cannot be longer than 150 characters",
      "Field cannot be left blank",
    ],
  },
  session: {
    currentUserId: 1,
  },
}

```