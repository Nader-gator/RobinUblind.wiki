# Sample State

```js
{
  entities: {
    stocks:{
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        NASDAQcode: "APPL",
        companyName: "Apple"
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        NASDAQcode: "AMZN",
        companyName: "Amazon"
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        NASDAQcode: "MSFT",
        companyName: "Microsoft"
      }
    }
    users: {
      1: {
        id: 1,
        email: "nader.arb72@gmail.com",
        watchlist: {
          1,
          3
        },
        bankroll: 14823,
        purchaseHistory: {
          2: {
            stockID: 2,
            purchasePrice: 800,
            numberOfShares: 150,
            purchaseDate: "02/05/2014",
            sellDate: NULL
          }
        }
      },
      2: {
        id: 2,
        email: "nader.arb93@gmail.com",
        watchlist: {
          2
        },
        bankroll: 54
      }
    },

  },
  ui: {
    loading: true/false,
    purchasePending: true/false
      },
  errors: {
    login: [
      "Incorrect username/password combination"],
    purchase: ["insufficient funds"],
    sale: ["not enough shares to sell"]
      },
  session: { currentUserId: 25}
}
```