```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "rick",
        email: "rick@adultswim.com"
      },
      2: {
        id: 2,
        username: "morty",
        email: "morty@adultswim.com"
      },
      3: {
        id: 3,
        username: "birdperson",
        email: "birdperson@adultswim.com"
      }
    },
    session: { currentUserId: 1 },
    friends: {
      1: {
        id: 3,
        username: "birdperson"
      }
    expenses: {
      1: {
        title: "beers"
        amount: 300.00
        date: 2020-03-05
        you_owe: 150.00
        you_are_owed: 150.00
      },
      2: {
        title: "Investor Megaparty Extravaganza / Networking Event",
        amount: 2008042.37,
        date: 2020-03-15,
        you_owe: 1004021.18
        you_are_owed: 1004021.19
      }
    }
  },
  ui: {
    modal: null
  },
  errors: {
    login: ["Incorrect username/password combination"],
    friendship: ["You cannot add yourself as a friend"],
    expense: ["Expense title cannot be blank"]
  },
}