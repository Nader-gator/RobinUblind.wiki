#
Sample State

  ```js
{
  entities: {
    stocks:{
      1: {
        id: 1,
        NASDAQcode: "APPL",
        companyName: "Apple"
      },
      2: {
        id: 2,
        NASDAQcode: "AMZN",
        companyName: "Amazon"
      },
      3: {
        id: 3,
        NASDAQcode: "MSFT",
        companyName: "Microsoft"
      }
    }
    user:{
        id: 1,
        email: "nader.arb72@gmail.com",
        bankroll: 14823,
        },
    purchaseHistory: 
      1.{
        stockID: 2,
        purchasePrice: 800,
        numberOfShares: 150,
        purchaseDate: "02/05/2014",
        sellDate: NULL
       },
       2. {
         stockID: 6,
         purchasePrice: 85,
         numberOfShares: 50,
         purchaseDate: "02/05/2012",
         sellDate: "05/05/2015",
         sellprice: 120
       }
      },
    watchlist:{1,3},
    news: { 
      1: {
         title: "Tesla lays off 200 employees"
          summery: "..."
         }
        }
  ui: {
    loading: {
               newsLoading: true,
             }
    purchasePending: true/false
      },
    searchedStocks: 
        {
           {company_name: apple,
            nasdaq_code: AAPL
        }
        }
  errors: {
    login: [
      "Incorrect username/password combination"],
    purchase: ["insufficient funds"],
    sale: ["not enough shares to sell"]
      },
  session: { currentUserId: 25}
}
```