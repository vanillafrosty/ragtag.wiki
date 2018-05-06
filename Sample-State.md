# Sample State
```
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "this is not a dance",
        author_id: 11,
        likes: 12,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        author_id: 25,
        likes: 45,
        current_user_likes: true
      },
      3: {
        id: 3,
        body: "mayhaps I will sleep for the winter",
        author_id: 25,
        likes: 16,
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "https://sample.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://sample.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://sample.jpg"
      },
      57: {
        id: 57,
        username: "blue_hawk",
        img_url: "https://sample.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Must include an image"],
  },
  session: { 
    id: 57 
  }
}
```