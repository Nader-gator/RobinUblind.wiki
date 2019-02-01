#
Sample State

  ```js
{
  "entities":{
    "currentStock":{
      "qoute": {"delayedPrice": "150","symbol": "APPL"},
      "chart":["(data to draw chart)"]
    },
    "news": ["(news items from API)"],
    "transactions": [
      ["(chart data for transactions in the selected range)"],
      ["(data for users portfolio value today)"]
    ],
    "user":{
      "id": "20",
      "email": "email@email.com",
      "bankroll": "24030"
    },
    "watchlist":[
      "APPL","MSFT"
    ]

  },
  "errors":{
    "session": ["username cant be blank"],
    "stock": ["stock not found"]
  },
  "session": {
    "id": "20"
  },
  "UI":{
    "chartData": "156",
    "loading":{
      "newsLoading": "true",
      "stockLoading": "false",
      "transactionLoading": "false"
    },
    "searchedStock": [
      "APPL","AMD"
    ],
    "transactionStatus":["purchase successful"]
    
  }


}
```