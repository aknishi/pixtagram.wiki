```
{
  entities: {   
    users: {
      1: {
        id: 1,
        username: "aknishi",
        name: "Adrian Kawanishi",
        email: "adrian@example.com",
        passwordDigest: "hashedpass123",
        sessionToken: "urlsafe123456",
        profile_photo: "will_work_on_this_later.jpg",
        postIds: [1,3],
        followersIds: [2,3],
        followingIds: [2,3]
        },
      2: {
        id: 2,
        username: "jordan8",
        name: "Jordan B.",
        email: "jordan@example.com",
        passwordDigest: "hashedpass123",
        sessionToken: "urlsafe123456",
        profile_photo: "will_work_on_this_later.jpg",
        postIds: [2],
        followersIds: [3]
        followingIds: [1,3]
      },
      3: {
        id: 3,
        username: "wonderer",
        name: "Wonder World",
        email: "wonderer@example.com",
        passwordDigest: "hashedpass123",
        sessionToken: "urlsafe123456",
        profile_photo: "will_work_on_this_later.jpg",
        postIds: [],
        followersIds: [1]
        followingIds: [1,2]
      }
    },
    posts: {
      1: {
        id: 1,
        user_id: 1,
        photo_url: "some_name.jpg",
        body: "A nice day at the beach",
        location: "Mission Beach",
        likes: 10,
        commentIds: [1,2]
      },
      2: {
        id: 2,
        user_id: 2,
        photo_url: "some_other_name.jpg",
        body: "Ice cream!!!",
        location: "Smitten",
        likes: 30,
        commentIds: []
      },
      3: {
        id: 3,
        user_id: 1,
        photo_url: "some_photo_name.jpg",
        body: "",
        location: "",
        likes: 23,
        commentIds: [3]
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 1,
        post_id: 1
        comment_id: nil,
        body: "Was the water cold?",
        Likes: 0,
        replyIds[1]
      },
      2: {
        id: 2,
        author_id: 3,
        post_id: 1
        comment_id: 1,
        body: "Didn't go in tbh",
        Likes: 4,
        replyIds[]
      },
      3: {
        id: 3,
        author_id: 3,
        post_id: 3
        comment_id: nil,
        body: "That looks awesome",
        Likes: 1,
        replyIds[]
      }
    },   
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password"],
      NewUser: ["Username and/password cannot be blank"],
      Post: ["A photo must be uploaded with the post"]
    },
    session: { currentUserId: 1 }
}
```