```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: jochen@appacademy.com,
        location: New York,
        reservationIDs: [1, 2]
      },
      2: {
        id: 2,
        email: harley@appacademy.com,
        location: New York,
        reservationIDs: [3]
      }
    },
    lunches: {
      1: {
        id: 1,
        name: "Chicken over Rice",
        description: "The thing I miss the most about pre-social isolation", 
        size: "medium"
        restaurantID: 1       
      },
      2: {
        id: 2,
        name: "Steak and eggs",
        description: "Another one of Jo's favorite foods", 
        size: "large"
        restaurantID: 1  
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "Halal Cart by the 86th St Q stop", 
        location: "83rd st. and 2nd ave."
        lunches: [1, 2] 
      }
    }, 
   reservations: {
      99: {
        userID: 1, 
        lunchID: 2      
      },
      100: {
        userID: 3, 
        lunchID: 2 
      }
    },
  },
  ui: {
    loading: true/false
    modal: modal1 (for the reservation form) 
    tempEmail: forsignup@gmail.com
  },
  errors: {
    session: ["Incorrect username/password combination"],
    reservationForm: ["Cannot make multiple reservations in a day"],
    reservationForm: ["No remaining meals"]
  },
  session: { 
      currentUserId: 25,
      temp_email: thisisatemporaryemail@gmail.com 
   }
}
```
