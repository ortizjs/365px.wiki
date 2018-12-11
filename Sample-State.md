```js
{
  entities: {
    users: {
      1: {
        id: 1,
        userName: "jimmbo_123",
        email: "jimmy_h123@gmail.com",
        firstName: "Jim",
        lastName: "Halpert",
        followersIds: [2, 3]
      },
      2: {
        id: 2,
        userName: "DwigthKSchrute",
        email: "second_one@gmail.com",
        firstName: "Dwight",
        lastName: "Schrute",
        followersIds: [3, 4]
      }
    },
    photos: {
      1: {
        id: 1,
        title: "My first photo",
        description: "My very own first photo",
        fileName: "my_first_picture",
        location: "backend",
        likes: 100
        tags: ["first_one", "only_one"]
      },
      2: {
        id: 2,
        title: "My beets",
        description: "I love beets"
        fileName: "beets_picture",
        location: "my_farm",
        likes: 10
        tags: ["beets", "yum", "nature"]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["Photo title cannot be blank"]
  },
  session: { currentUserId: 07 }
}
```