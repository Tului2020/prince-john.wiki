```js
{ entities:

   { stocks: { 
      '1': { id: 1, ticker: 'TYME', description: 'Tyme Technologies, Inc.' },
      '2': { id: 2, ticker: 'QYLD', description: 'ETF that tracks Nasdaq 100 stocks' },
      '3': { id: 3, ticker: 'UAL',  description: 'United Airlines Holdings, Inc.' } },

     users: { 
      '1': { id: 1, username: 'crazystocker' },
      '2': { id: 2, username: 'nostradamus' } },

     userStocks: { 
      '1': { user_id: 1, stock_id: 1, amount: 100 },
      '2': { user_id: 1, stock_id: 3, amount: 100 },
      '3': { user_id: 2, stock_id: 2, amount: 100 },
      '4': { user_id: 2, stock_id: 3, amount: 100 } }
   }, 

   errors:{ 
   login: [ 'Incorrect username/password combination' ],
   limitOrder: [ 'limit price is too high' ] },
   

   session: { currentUserId: 2 },

   ui: {
      loading: true/false,
      modal: true/false
   }
}

```


