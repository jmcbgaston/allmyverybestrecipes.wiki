# Postgres Database Schema
## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `recipes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id          `| integer   | not null, primary key          |
| `author_id   `| integer   | not null, indexed, foreign key |
| `favorited_id`| integer   | not null, indexed, foreign key |
| `title       `| string    | not null                       |
| `description `| string    | not null                       |
| `directions  `| string    | not null                       |
| `created_at  `| datetime  | not null                       |
| `updated_at  `| datetime  | not null                       |
* index on `author_id, unique: true`
* `author_id` references `user`
* index on `favorited_id, unique: true`
* `favorited_id` references `user`

## `recipe_ingredients`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id            `| integer   | not null, primary key |
| `recipe_id     `| integer   | not null, foreign key |
| `ingredient_id `| integer   | not null, foreign key |
| `created_at    `| datetime  | not null              |
| `updated_at    `| datetime  | not null              |
* index on `recipe_id, unique: true`
* `recipe_id` references `recipe`
* index on `ingredient_id, unique: true`
* `ingredient_id` references `ingredient`
* joins table


## `shopping_lists`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id          `| integer   | not null, primary key |
| `owner_id    `| integer   | not null, foreign key |
|`quantity    `| integer   | not null              |
| `created_at  `| datetime  | not null              |
| `updated_at  `| datetime  | not null              |
* index on `owner_id, unique: true`
* `owner_id` references `user`


## `shopping_list_ingredients`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id            `| integer   | not null, primary key |
| `shopping_list_id     `| integer   | not null, foreign key |
| `ingredient_id `| integer   | not null, foreign key |
| `created_at    `| datetime  | not null              |
| `updated_at    `| datetime  | not null              |
* index on `shopping_list_id, unique: true`
* `shopping_list_id` references `shopping_list`
* index on `ingredient_id, unique: true`
* `ingredient_id` references `ingredient`
* joins table


## `ingredients`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id               `| integer   | not null, primary key |
| `name             `| string    | not null              |
| `quantity_type    `| string    | not null              |
| `created_at       `| datetime  | not null              |
| `updated_at       `| datetime  | not null              |


## `reviews`
| column name | data type |             details            |
|-----------|---------|------------------------------|
| `id          `| integer   | not null, primary key          |
| `recipe_id   `| integer   | not null, indexed, foreign key |
| `reviewer_id `| integer   | not null, indexed, foreign key |
| `body        `| string    | not null                       |
| `created_at  `| datetime  | not null                       |
| `updated_at  `| datetime  | not null                       |
* index on `recipe_id, unique: true`
* `recipe_id` references `recipe`
* index on `reviewer_id, unique: true`
* `reviewer_id` references `user`
