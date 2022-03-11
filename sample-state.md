```{
  entities: {
    post: {
      1: {
        id: 1,
        authorId: 2,
      },
      2: {
        id: 2,
        authorId: 6,
      },
      3: {
        id: 3,
        authorId: 7,
      }
    },
    users: {
      27: {
        id: 27,
        username: "cat_lover",       
      },
      36: {
        id: 36,
        username: "dog_lover",
      }
    },
    follows: {
        1: {
           id: 1, 
           userId: 27,
           postId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post pet_name cannot be blank"],
  },
  session: { currentUserId: 27 }
}```