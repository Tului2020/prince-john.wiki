```js
{ entities:

   { stocks: { 
      '1': { id: 1, ticker: 'TYME', description: 'Tyme Technologies, Inc.' },
      '2': { id: 2, ticker: 'QYLD', description: 'ETF that tracks Nasdaq 100 stocks' },
      '3': { id: 3, ticker: 'UAL',  description: 'United Airlines Holdings, Inc.' } },

     users: { 
      '1': { id: 1, username: 'crazystocker', balance: 10000 },
      '2': { id: 2, username: 'nostradamus', balance: 10000 } },

     userStocks: { 
      '1': { userId: 1, stockId: 1, amount: 100, unitPrice: 10.05 },
      '2': { userId: 1, stockId: 3, amount: 100, unitPrice: 44 },
      '3': { userId: 2, stockId: 2, amount: 100, unitPrice: 22.5 },
      '4': { userId: 2, stockId: 3, amount: 100, unitPrice: 42.5 } }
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


