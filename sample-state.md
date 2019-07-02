```JS
{
  entities: {
    users: {
      1: {
         id: 1,
         email: "bart.simpson@sprgfld-ele.edu"
         fname: "Bart"
         lname: "Simpson"
      },
      2: {
         id: 2,
         email: "tobias.dundridge@900dollarydoos.com.au"
         fname: "Tobias"
         lname: "Dundridge"
      },
      3: {
         id: 3,
         email: "andy@thegoodword.gov.au"
         fname: "Andy"
         lname: "Prime Minister"
      }
    },
    wallets: {
      1: {
         id: 1,
         title: "My Piggybank"
         userId: 1
      },
      2: {
         id: 2
         title: "Dollarmite"
         userId: 2
      },
      3: {
         id: 3
         title: "Engadine Maccas"
         userId: 3
      },
    },
    currencies: {
      1: {
         id: 1,
         type: "USD"
         balance: 347.00
      },
      2: {
         id: 1,
         type: "AUD"
         balance: 900.00
      },
      3: {
         id: 1,
         type: "GBP"
         balance: 120.00
      },
    },
    wallets_currencies: {
      1: {
         id: 1
         walletId: 2
         currencyId: 2
      },
      2: {
         id: 2
         walletId: 1
         currencyId: 1
      },
      3: {
         id: 3
         walletId: 3
         currencyId: 3
      }
    },
    transactions: {
      1: {
         id: 1
         authorId: 
         routeId: 
         workoutId: 
      },
      2: {
         id: 2
         authorId: 
         routeId: 
         workoutId: 
      },
      3: {
         id: 3
         authorId: 
         routeId: 
         workoutId: 
      }
    },
    friends: {
      1: {
         id: 1,
         userId: 1
         friendId: 2 
      },
      2: {
         id: 1,
         userId: 3
         friendId: 1 
      },
      3: {
         id: 1,
         userId: 2
         friendId: 1 
      }
    }
  },
  ui: {

  },
  errors: {
    login: ["Invalid email or password"],  
  },
  session: { currentUserId: 1 }
}