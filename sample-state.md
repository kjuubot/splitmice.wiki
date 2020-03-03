```
{
  entities: {
    groups: {
      1: {
        id: 1,
        title: "Coachellaaaa",
        includedExpenseIds: [1, 2, 3]    
      },
      2: {
        id: 2,
        title: "Investor Megaparty Extravaganza / Networking Event",
        includedExpenseIds: [4, 5, 6, 7, 8, 9, 10]
      },
      3: {
        id: 3,
        title: "you know",
        includedExpenseIds: [11]
      },
    },
    users: {
      1: {
        id: 1,
        name: "Jack Dorsey",
        email: "jack@twitter.com"
        joinedGroupIds: [1, 2, 3]
      },
      2: {
        id: 2,
        name: "Elon Musk",
        email: "elon@tesla.com"
        joinedGroupIds: [2]
      },
      3: {
        id: 3,
        name: "Mark Zuckerberg",
        email: "mark@facebook.com"
        joinedGroupIds: [1, 3]
      }
    },
    expenses: {
      1: {
        id: 1
        title: "airbnb",
        amount: 6042.22,
        payerId: 1
      },
      2: {
        id: 2
        title: "food",
        amount: 2387.83,
        payerId: 1
      },
      3: {
        id: 3
        title: "flights",
        amount: 1840.98,
        payerId: 3
      },
      4: {
        id: 4
        title: "open bar",
        amount: 30000.00,
        payerId: 2
      },
      5: {
        id: 5
        title: "girls",
        amount: 10000.00,
        payerId: 2
      },
      6: {
        id: 6
        title: "children's choir",
        amount: 100.00,
        payerId: 2
      },
      11: {
        id: 11
        title: "legal",
        amount: 1557818.92,
        payerId: 3
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    groupForm: ["Group title cannot be blank"],
  },
  session: { currentUserId: 3 }
}