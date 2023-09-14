## HTML 

- `GET /` - `StaticPagesController#Frontendindex`

## API Endpoints

### `users`

- `GET /api/users` - Returns the users information
- `POST /api/users` - Sign Up 

### `session`

- `GET /api/session` - Restore session 
- `POST /api/session` - login 
- `DELETE /api/session` - logout

### `products`

- `GET /api/products` - Returns all of the products 
- `GET /api/products/:id` - Returns a single product with its information 

### `cart_items`

- `GET /api/cart_items` - returns the carts information 
- `POST /api/cart_items` - Adds an item to cart 
- `PATCH /api/cart_items/:id` - Update cart 
- `DELETE /api/cart_items/:id` - Delete item from cart 

### `reviews` 

- `POST /api/reviews` - Add review 
- `PATCH /api/reviews/:id` - Edit review 
- `DELETE /api/reviews/:id` - Delete review



