```js

{
  entities: {
    users: {
      2: {
        id: 2,
        username: "jimmyd",
        img_url: "http://imgur.com/123abc",
        followers: [3, 5, 6, 7],
        following: [3, 10],
        authored_stories: [10, 11, 12],
        current_user_follows: false
      },
      10: {
        id: 10,
        username: "roses34",
        img_url: "http://imgur.com/2oub4Y",
        followers: [2],
        following: [9, 23, 24],
        authored_stories: [23, 24],
        current_user_follows: true
      },
      11: {
        id: 10,
        username: "hunter12",
        img_url: "http://imgur.com/2oub4Y",
        followers: [4, 13, 56, 57, 59],
        following: [1, 3, 4, 5, 6],
        authored_stories: [13, 14, 15, 16, 17],
        current_user_follows: false
      }
    },
    stories: {
      5: {
        id: 5,
        title: "Sennacy",
        img_url: "http://en.wikipedia.org/.../battleship.png",
        body: "...very long text...", // current story has full body
        author_id: 3,
        updated_at: "2017-11-19T05:30:09.541Z",
        comments: [4, 5, 34], // current story displays comments
        likes: [2, 5, 6], // current story displays like count
        current_user_likes: false // to toggle likes for current user
      },
      23: {
        id: 23,
        title: "Why Not?",
        img_url: "http://en.wikipedia.org/.../thing.png",
        author_id: 10,
        updated_at: "2017-11-20T02:43:53.541Z"
      },
      24: {
        id: 24,
        title: "Why Even?",
        img_url: "http://en.wikipedia.org/.../other_thing.png",
        author_id: 10,
        updated_at: "2017-11-20T02:45:00.541Z"
      },
    },
    comments: {
      4: {
        id: 4,
        body: "How very profound.",
        story_id: 5,
        author_id: 6
      },
      5: {
        id: 5,
        body: "I totally agree with you!",
        story_id: 5,
        author_id: 10
      },
      6: {
        id: 6,
        body: "Check out these 5 COOL TRICKS to get you the job of your Dreams!",
        story_id: 5,
        author_id: 45
      },
    },
  },
  ui: {
    loading: false/true
  },
  errors: {
    session: ["Invalid credentials."],
    post_form: ["Title or body cannot be blank."],
    comment_form: ["Body cannot be blank."]
  },
  session: {
    currentUser:{
      id: "2",
      username: "jimmyd",
      img_url: "http://imgur.com/123abc"
    }
  }
}

```