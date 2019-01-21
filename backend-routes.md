# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the bankroll, purchase history, portfolio, and watchlist of user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `stocks`
+ `GET /api/stock/:id` - returns relevant stock information

### `transactions`
+ `GET /api/transactions` - returns list of all current users transactions
+ `GET /api/transactions/:id` - shows details of specific transaction
+ `POST /api/transactions` - creates a new transaction