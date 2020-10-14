# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` -sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `recipes`
* `GET /api/recipes/` - returns relevant recipes (filtered by `data`/`params`)
* `GET /api/recipes/:id` - returns recipe
* `POST /api/recipes` - creates a recipe
* `PATCH /api/recipes/:id` - edit a recipe
* `DELETE /api/recipes/:id` - remove a recipe

### `reviews`
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

### `shopping_list`
* `PATCH /api/shopping_list/:id` - edit the shopping_list
