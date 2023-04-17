```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "coffee_bean"
      },
      2: {
        id: 2,
        username: "jelly_bean"
      },
      3: {
        id: 3,
        username: "mr_bean"
      }
    },
    lists: {
      11: {
        id: 11,
        user_id: 1,
        title: "Favorites"       
      },
      25: {
        id: 25,
        user_id: 3,
        title: "San Francisco Beans"
      }
    },
    listItems: {
        1: {
           id: 1, 
           listId: 11,
           businessId: 4
        },
        2: {
           id: 2, 
           listId: 11,
           businessId: 421
        },
        3: {
           id: 3, 
           listId: 25,
           businessId: 42
        },
        4: {
           id: 4, 
           listId: 25,
           businessId: 41
        }
    },
    ratings: {
        1: {
           id: 1, 
           rating: 4, 
           comment: "the coffee was amazing.",
           businessId: 421,
           userId: 1
        },
        2: {
           id: 2, 
           rating: 5, 
           comment: "love the ambience, love the coffee",
           businessId: 41,
           userId: 1
        },
        3: {
           id: 3, 
           rating: 4, 
           comment: "",
           businessId: 11,
           userId: 2
        }
    },
    businesses: {
        4: {
           id: 4, 
           name: "Chromatic Coffee", 
           yelpRating: 4.3,
           beanRating: 4.8
        },
        41: {
           id: 41, 
           name: "Blue Bottle Coffee", 
           yelpRating: 4.7,
           beanRating: 4.9
        },
        42: {
           id: 42, 
           name: "Beanstalk Cafe", 
           yelpRating: 4.0,
           beanRating: 4.2
        }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Invalid username or password"],
    rating: ["Rating cannot be blank"],
    listCreation: ["Please enter a title for your list"]
    
  },
  session: { currentUserId: 1 }
}
```