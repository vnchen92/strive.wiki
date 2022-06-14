```
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "Morning run",
        body: "Trying to stay in control with pacing 10:15 - 10:40",
        authorId: 4
      },
      2: {
        id: 2,
        title: "Need carbs",
        body: "",
        authorId: 6
      },
      3: {
        id: 3,
        title: "En route to becoming a marathon connoisseur",
        body: "20 miles down!!!",
        authorId: 3
      }
    },
    comments: {
      5: {
        id: 5,
        body: "You got this!!",
        userId: 4,
        postId: 3
     },
      2: {
        id: 2,
        body: "That's waaaay better than me",
        userId: 2,
        postId: 1
     }
    },
    users: {
      9: {
        id: 9,
        username: "nomNoms",       
      },
      7: {
        id: 7,
        username: "sourD"
      }
    },
    kudos: {
        1: {
           id: 1, 
           userId: 4,
           postId: 3
        }
    },
    follows: {
        1: {
           id: 1, 
           followerId: 4,
           followsId: 3
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    PostForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 9 }
}
```