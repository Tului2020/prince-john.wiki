```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        ticker: "TYME",
        description: "Tyme Technologies, Inc.",
      },
      2: {
        id: 2,
        ticker: "QYLD",
        description: "ETF that tracks Nasdaq 100 stocks",
      },
      3: {
        id: 3,
        ticker: "UAL",
        description: "United Airlines Holdings, Inc.",
      }
    },
    users: {
      1: {
        id: 1,
        username: "crazystocker",       
      },
      2: {
        id: 2,
        username: "nostradamus"
      }
    },
  },
  user_stocks {
      1: {
        user_id: 1,
        stock_id: 2
      },
      2: {
        user_id: 1,
        stock_id: 3
      },
      3: {
        user_id: 2,
        stock_id: 2
      },
      4: {
        user_id: 2,
        stock_id: 3
    }
  },

  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["limit price is too high"],
  },
  session: { currentUserId: 2 }
}
```


