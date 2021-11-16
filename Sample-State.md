``` Javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        email: "spiderman@gmail.com",
        password_digest: "65asdf465ad645asd465645a",
        session_token: "98sd7f89sd7",
      },
      2: {
        id: 2,
        email: "hoiyah@gmail.com",
        password_digest: "ja685sa4df654sd65f",
        session_token: "54sd65f46s5d",
      },
      3: {
        id: 3,
        email: "fullstack@gmail.com",
        password_digest: "23jh4kj234jklnsdf4sd545",
        session_token: "321sdadf512",
      },
    },
    profiles: {
      1: {
        id: 1,
        first_name: "Spider",
        last_name: "Man",
        pronouns: "he/him/his",
        location: "New York City, New York",
        headline: "Web-slinging Hero",
        about: "about",
        user_id: 1,
      },
      2: {
        id: 2,
        first_name: "Hoi",
        last_name: "Yah",
        pronouns: null,
        location: "San Francisco, California",
        headline: "CEO @ Google",
        about: null,
        user_id: 2,
      },
      3: {
        id: 3,
        first_name: "Full",
        last_name: "Stack",
        pronouns: "she/her/hers",
        location: "Irvine, California",
        headline: "Professor at UC Irvine",
        about: "about",
        user_id: 3,
      },
    },
    experiences: {
      1: {
        id: 1,
        title: "Head Chef",
        company: "In n Out",
        location: "San Francisco",
        employment_status: false,
        description: "description",
        start_date: "Sept 2021",
        end_date: "Sept 2021",
        profile_id: 2,
      },
      2: {
        id: 1,
        title: "Superhero",
        company: "self-employed",
        location: "New York City",
        employment_status: true,
        description: "description",
        start_date: "Sept 2021",
        end_date: "Sept 2021",
        profile_id: 1,
      },
      3: {
        id: 3,
        title: "Ice Cream Server",
        company: "Baskin Robbins",
        location: "San Francisco",
        employment_status: true,
        description: "description",
        start_date: "Sept 2021",
        end_date: "Sept 2021",
        profile_id: 2,
      },
    },
    educations: {
      1: {
        id: 1,
        school: "UC Irvine",
        degree: "Ph.D.",
        field: "Data Science",
        start_date: "Sept 2021",
        end_date: "Sept 2022",
        profile_id: 3,
      },
      2: {
        id: 2,
        school: "San Francisco State University",
        degree: null,
        field: null,
        start_date: "Sept 2017",
        end_date: "June 2021",
        profile_id: 2,
      },
    },
    posts: {
      1: {
        id: 1,
        body: "body",
        user_id: 1,
      },
      2: {
        id: 2,
        body: "body",
        user_id: 1,
      },
      3: {
        id: 3,
        body: "body",
        user_id: 3,
      },
    },
    connections: {
      1: {
        id: 1,
        owner_id: 1,
        connection_id: 2,
        request_accepted: true,
      },
      2: {
        id: 2,
        owner_id: 2,
        connection_id: 1,
        request_accepted: true,
      },
      3: {
        id: 3,
        owner_id: 3,
        connection_id: 1,
        request_accepted: false,
      },
      4: {
        id: 4,
        owner_id: 3,
        connection_id: 2,
        request_accepted: true,
      },
      5: {
        id: 5,
        owner_id: 2,
        connection_id: 3,
        request_accepted: true,
      },
    },
    comments: {
      1: {
        id: 1,
        body: "body",
        commenter_id: 2,
        post_id: 1,
      },
      2: {
        id: 2,
        body: "body",
        commenter_id: 2,
        post_id: 3,
      },
      3: {
        id: 3,
        body: "body",
        commenter_id: 1,
        post_id: 3,
      },
    },
    likes: { // bonus
      1: {
        id: 1,
        liker_id: 1,
        is_for_post: true,
        entity_id: 1,
      },
      2: {
        id: 2,
        liker_id: 2,
        is_for_post: false,
        entity_id: 1,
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
  ui: {
    loading: true / false,
    profileModal: ["Edit Profile"],
    experienceModal: ["Add Experience", "Edit Experience"],
    educationModal: ["Add Education", "Edit Education"],
  },
  session: {
    currentUserId: 1,
  },
}

```