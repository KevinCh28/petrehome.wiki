```{
  entities: {
    post: {
      1: {
        id: 1,
        authorId: 2,
        followerId: [],
        petName: "Coyote",
        petAge: 1,
        petBreed: Husky,
        petGender: F,
        dogOrCat: "dog",
      },
      2: {
        id: 2,
        authorId: 6,
        followerId: [],
        petName: "Nugget"
        petAge: 3,
        petBreed: Corgi,
        petGender: M,
        dogOrCat: "dog",
      },
      3: {
        id: 3,
        authorId: 36,
        followerId: [27],
        petName: "Mango",
        petAge: 10,
        petBreed: Yorkshire Terrier,
        petGender: M,
        dogOrCat: "dog",
      }
    },
    users: {
      27: {
        id: 27,
        username: "cat_lover",
        email: "cat_lover@mail.com",
        favoritesIds: [],
        messageIds: [1],
      },
      36: {
        id: 36,
        username: "dog_lover",
        email: "dog_lover@mail.com",
        favoritesIds: [],
        messageIds: [],
      }
    },
    favorites: {
        1: {
           id: 1, 
           userId: 27,
           postId: 3
        }
    },
    messages: {
        1: {
           id: 1,
           userId: 36,
           receiverId: 27
        }
    },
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