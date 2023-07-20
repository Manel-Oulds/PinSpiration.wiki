# Sample State


```javascript
{
   entities: {
     users: {
       1: {
           id: 1,
           username: "user1",
           email: "user1@gmail.com",
           birthdate: "01-01-1999",
           pins: [3,5],
           boards: [2],
           follows: [1, 3]

       },
       2: {
           id: 2,
           username: "Loulou",
           email: "loulou@gmail.com",
           birthdate: "02-11-2002",
           pins: [3,5],
           boards: [1],
           follows: [3]

       },
       3: {
           id: 3,
           username: "Meli",
           email: "meli@gmail.com",
           birthdate: "02-01-1992",
           pins: [6],
           boards: [],
           follows: [2]
    },
     pins: {
       1: {
           id: 1,
           title: "Eiffel Tower",
           description: "Paris", 
           userId: 1,
           boardId: 1
       },
       2: {
           id: 2,
           title: "Zoo",
           description: "zoo and amusement park, Italy", 
           userId: 2,
           boardId: 2
       },
       3: {
           id: 3,
           title: "Chocolate",
           description: "Best Belgian chocolate with complex flavor", 
           userId: 3,
           boardId: 3
       }
     },
     boards: {
        1: {
           id: 1,
           name: "Yammy!! My best recipes ",
           ownerId: 1,
           pins: [1,2]
        },
        2: {
           id: 2,
           name: "Vacation ",
           ownerId: 2,
           pins: [3]
        },
     },
     followers: {
        1: {
           id: 1,
           followId: 2
        },
        2: {
           id: 2,
           followId: 1
        },
        3: {
           id: 3,
           followId: 1
        },
        4: {
           id: 4,
           followId: 3
        }
     },
     Comments: {
        1: {
           id: 1,
           userId: 2,
           pinId: 1
        },
        2: {
           id: 2,
           userId: 1,
           pinId: 2
        },
        3: {
           id: 3,
           userId: 4,
           pinId: 5
        },
        4: {
           id: 4,
           userId: 3,
           pinId: 3
        }
     },

     Likes: {
        1: {
           id: 1,
           userId: 2,
           pinId: 1
        },
        2: {
           id: 2,
           userId: 1,
           pinId: 2
        },
        3: {
           id: 3,
           userId: 4,
           pinId: 5
        },
        4: {
           id: 4,
           userId: 3,
           pinId: 3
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