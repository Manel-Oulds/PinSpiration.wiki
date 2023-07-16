# Sample State


```javascript
{
   entities: {
     users: {
       1: {
           id: 1,
           username: "user1",
           email: "user1@gmail.com",
           age: 25,
           pins: [3,5],
           boards: [2],
           followers: [1, 3],
           comments: [1, 5],
           likes: [2,3,5]


       },
       2: {
           id: 2,
           username: "Loulou",
           email: "loulou@gmail.com",
           age: 18,
           pins: [3,5],
           boards: [1],
           followers: [3],
           comments: [2, 5],
           likes: [1]
       },
       3: {
           id: 3,
           username: "Meli",
           email: "meli@gmail.com",
           age: 38,
           pins: [6],
           boards: [],
           followers: [2],
           comments: [2, 3]
           likes: [4]
       }
    },
     pins: {
       1: {
           id: 1,
           title: "Eiffel Tower",
           description: "Paris", 
           user_id: 1,
           board_id: 1
       },
       2: {
           id: 2,
           title: "Zoo",
           description: "zoo and amusement park, Italy", 
           user_id: 2,
           board_id: 2
       },
       3: {
           id: 3,
           title: "Chocolate",
           description: "Best Belgian chocolate with complex flavor", 
           user_id: 3,
           board_id: 3, 
       }
     },
     boards: {
        1: {
           id: 1,
           name: "Yammy!! My best recipes ",
           owner_id: 1,
           pins: [1,2]
        },
        2: {
           id: 2,
           name: "Vacation ",
           owner_id: 2,
           pins: [3]
        },
     },
     followers: {
        1: {
           id: 1,
           follower_id: 2
        },
        2: {
           id: 2
           follower_id: 1
        },
        3: {
           id: 3
           follower_id: 1
        },
        4: {
           id: 4
           follower_id: 3
        }
     },
     Comments: {
        1: {
           id: 1,
           user_id: 2,
           pin_id: 1
        },
        2: {
           id: 2
           user_id: 1,
           pin_id: 2
        },
        3: {
           id: 3
           user_id: 4,
           pin_id: 5
        },
        4: {
           id: 4
           user_id: 3,
           pin_id: 3
        }
     },

     Likes: {
        1: {
           id: 1,
           user_id: 2,
           pin_id: 1
        },
        2: {
           id: 2
           user_id: 1,
           pin_id: 2
        },
        3: {
           id: 3
           user_id: 4,
           pin_id: 5
        },
        4: {
           id: 4
           user_id: 3,
           pin_id: 3
        }
     }
   },
   ui: {
	modalOpen: true
	},
   errors: {
	userErrors: ["Username/ Password can't be blank"],
	sessionErrors: ["Username/ Password incorrect"],
	pinErrors: ["Title can't be blank"],
	boardErrors: ["Title can't be blank"]


	}
}