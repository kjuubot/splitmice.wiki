# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `expenses`
* `GET /api/expenses` - displays all relevant expenses
* `POST /api/expenses` - creates an expense
* `PATCH /api/expenses/:id` - updates an expense
* `DELETE /api/expenses/:id` - removes an expense