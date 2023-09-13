```js

{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "My dog won't even step close to this food... Won't be buying again.",
        authorId: 1,
        productId: 1,
      },
      2: {
        id: 2,
        body: "Amazing product!",
        authorId: 2,
        productId: 2,
      },
    },
    users: {
      1: {
        id: 1,
        name: "Marcus Smart",
        email: "marcus@gmail.com",  
      },
      2: {
        id: 2,
        name: "Jayson Tatum",
        email: "jayson@gmail.com",
      }
    },
   products: {
      1: {
        id: 1,
        name: "Instinct RawBoost",
        category: "Dog Food",
        price: 84,
        rating: 2.7,
        details: "Great dog food!",
        flavorOptions: ["Lamb", "Beef", "Chicken"],
        sizeOptions: [4, 10, 19],
        colorOptions: ""
      },
      2: {
        id: 2,
        name: "Purina ONE",
        category: "Cat Food",
        price: 33.50,
        rating: 4.5,
        details: "Great cat food!",
        flavorOptions: ["Salmon", "Tuna", "Chicken"],
        sizeOptions: [3.5, 7, 16],
        colorOptions: ""
      },
   },
  cartItems: {
     id: 1,
     userId: 1,
     productId: 2,
     quantity: 3
   },
  },
  
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    email: ["Email is invalid."],
    password: ["Password is invalid."]
  },
  session: { currentUserId: 1 }
}

```