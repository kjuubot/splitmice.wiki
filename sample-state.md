```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jack",
        friendIds: [2, 3]
        createdExpenseIds: [3, 5]
      },
      2: {
        id: 2,
        name: "elon",
        friendIds: [1]
        createdExpenseIds: [1, 2, 4]
      },
      3: {
        id: 3,
        name: "mark",
        friendIds: [1]
        createdExpenseIds: [6]
      }
    },
    expenses: {
      1: {
        id: 1,
        title: "Coachellaaaa",
        amount: 6042.22,
        date: 2020-04-10,
        usersInvolvedIds: [1, 2]
      },
      2: {
        id: 2,
        title: "Investor Megaparty Extravaganza / Networking Event",
        amount: 200042.37,
        date: 2020-01-05,
        usersInvolvedIds: [1, 2]
      },
      3: {
        id: 3,
        title: "you know",
        amount: 3000000.00,
        date: 2020-03-02,
        usersInvolvedIds: [1, 3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    expenseForm: ["Expense title cannot be blank"],
  },
  session: { currentUserId: 3 }
}