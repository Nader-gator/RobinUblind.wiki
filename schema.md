# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `bankroll`        | integer   | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  

## `stocks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `NASDAQ_code`     | string    | not null, indexed              |
| `company_name`    | string    | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `NASDAQ_code, unique: true`
+ index on `company_name, unique: true`

## `watchlist`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `stock_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `stock_id` references `stocks`
+ index on `user_id`
+ index on `stock_id`

## `purchase_history`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `type` .             | string    | not null, buy/sell             |
| `user_id`            | integer   | not null, indexed, foreign key |
| `stock_id`           | integer   | not null, indexed, foreign key |
| `purchase_price`     | integer   |                                |
| `sale_price`         | integer   |                                |
| `sold_date`          | datetime  |                                |
| `purchase_date`      | datetime  |                                |
| `number_of_shares`   | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


+ `user_id` references `users`
+ `stock_id` references `stock`
+ index on `user_id`
+ index on `stock_id`
