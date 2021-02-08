# HTML
* `GET /` `StaticPagesController#root` 

# API Endpoints
## `users`
* `POST /api/users` - sign up user
* `PATCH /api/users/:id` - update user information
* `DELETE /api/users/:id` - delete user

## `session`
* `POST /api/session` - sign in user
* `DELETE /api/session` - sign out user

## `stocks`
* `GET /api/stocks` - get all stocks
* `GET /api/stocks/:id` - get info on a specific stock

## `user_stocks`
* `POST /api/user_stocks/` - buy stock
* `DELETE /api/user_stocks/:id` - cancel order
