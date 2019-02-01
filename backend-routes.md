# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `stock`
+ `GET /api/stock/` - returns relevant stocks for search

### `transactions`
+ `GET /api/user/:user_id/transactions` - returns list of all current users transactions
+ `POST /api/user/:user_id/transactions` - creates a new transaction