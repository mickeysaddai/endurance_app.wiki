```js
{
 entities: {
    workouts: {
      1: {
        id: 1,
        type: "running",
        userId: 1,
      },
      2: {
        id: 2,
        type: "running",,
        userId: 2,
      },
      3: {
        id: 3,
        type: "walking",
        userId: 3,
      }
    },
    users: {
      1: {
        id: 1,
        username: "kiki", 
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      2: {
        id: 2,
        username: "blue",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    likes: {
        1: {
           id: 1, 
           likerId: 2,
           workoutId: 1
        }
    },
   comments: {
        1: {
           id: 1, 
           commenterId: 2,
           workoutId: 1
        }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2 }
}
```
