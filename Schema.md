# `users`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `username`| string |not null, indexed, unique|
| `email` | string |not null, indexed, unique|
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `balance` | float | not null|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index `username, unique: true`
* index `email, unique: true`
* index `session_token, unique: true`
* `has_many :user_stocks` association with `user_stocks` table on `user_id`
* `has_many :stocks` association `through: user_stocks`, `source: stock`


# `user_stocks`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `user_id`| integer |not null, foreign key|
| `ticker` | string |not null| 
| `amount` | float |not null| 
| `unit_price` | float |not null| 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id `is a foreign key that will be used to join with `users` table
* `belongs_to :user` association with `users` table on `user_id`





