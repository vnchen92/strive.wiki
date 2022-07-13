```
{
  entities: {
    activities: {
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
      3: {
        5: {
          id: 5,
          body: "You got this!!",
          userId: 4,
          activityId: 3
        },
        6: {
          id: 6,
          body: "Woooohooooooooooo",
          userId: 3,
          activityId: 3
        }
      },
      1: {
        2: {
          id: 2,
          body: "That's waaaay better than me",
          userId: 2,
          postId: 1
        }
      }
    },
    users: {
      9: {
        id: 9,
        firstName: Vivian,
        lastName: Chen,
        email: viv@test.com      
      },
      7: {
        id: 7,
        firstName: Daniel,
        lastName: Chen,
        email: sourD@yahoo.com
      }
    },
    kudos: {
        1: {
           id: 1, 
           userId: 4,
           activityId: 3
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
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ActivityForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 9 }
}
```