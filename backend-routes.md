# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `groups`
* `GET /api/groups` - displays a group with members and expenses
* `POST /api/groups` - creates a group
* `PATCH /api/groups/:id` - updates a group
* `DELETE /api/groups/:id` - removes a group