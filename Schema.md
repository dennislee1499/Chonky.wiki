# Postgres Database Schema 

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many :reviews`
- `has_many :cart_items`


## `products`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`             | bigint    | not null, primary key     |
| `name`           | string    | not null, indexed, unique |
| `category`       | string    | not null                  |
| `price`          | float     | not null                  |
| `rating`         | float     | not null                  |
| `details`        | string    | not null                  |
| `color_options`  | string    | not null                  |
| `flavor_options` | string    | not null                  |
| `size_options`   | string    | not null                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |


- `has_many :reviews`
- `has_many :ratings`

## `cart_items`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `quantity`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `product_id` references `products`
- `belongs_to user`
- `belongs_to product`

## `reviews`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | string    | not null                       |
| `product_id`  | integer   | not null, indexed, foreign key |
| `author_id`   | integer   | not null, indexed, foreign key |
| `author_name` | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `product_id` references `products`
- `author_id` references `users`
- `belongs_to :author`
- `belongs_to :product`
