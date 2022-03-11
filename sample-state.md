```{
  entities: {
    post: {
      1: {
        id: 1,
        authorId: 2,
        followerId: [],
      },
      2: {
        id: 2,
        authorId: 6,
        followerId: [],
      },
      3: {
        id: 3,
        authorId: 36,
        followerId: [27],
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
           postId: 3
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post pet_name, pet_age, pet_breed, pet_gender cannot be blank"],
  },
  session: { currentUserId: 27 }
}