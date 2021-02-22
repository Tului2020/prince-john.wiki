```js
{ entities:

   { current_stocks: { 
       '0': {name: "OZON", amount: 100},
       '1': {name: "QYLD", amount: 100},
       '2': {name: "TSLA", amount: 50}},

     users: { 
      '1': { id: 1, username: 'crazystocker', balance: 10000 },
      '2': { id: 2, username: 'nostradamus', balance: 10000 } },

     stock_history: { 
       '0': {id: 1, user_id: 1, ticker: "TSLA", amount: 100, unit_price: 800, …}
       '1': {id: 2, user_id: 1, ticker: "QYLD", amount: 100, unit_price: 23, …}
       '2': {id: 3, user_id: 1, ticker: "OZON", amount: 100, unit_price: 60, …}
       '3': {id: 4, user_id: 1, ticker: "TSLA", amount: -50, unit_price: 100, …
   }, 

   errors:{ 
   login: [ 'Incorrect username/password combination' ]},
   

   session: { currentUserId: 2 },

   ui: {
      loading: true/false,
      modal: true/false
   }
}

```


