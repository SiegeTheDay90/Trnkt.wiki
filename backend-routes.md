# Backend Routes

## API Endpoints
### `users`
* `POST /api/users` - Create up a new user, save their information in the database
* `GET /api/users/:id` - Return a user object
* `PATCH /api/users/:id` - Update information of an existing user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `shops`
* `GET /api/shops` - Returns shops matching a given criteria
* `GET /api/shops/:id` - Returns a shop object
* `POST /api/shops` - Create a new shop, save its information in the database
* `PATCH /api/shops/:id` - Update information of an existing shop
* `DELETE /api/shops/:id` - Remove a shop from the database

### `products`
* `GET /api/products` - Returns products matching a given criteria
* `GET /api/products/:id` - Returns a product object
* `POST /api/products` - Create a new product, save its information in the database
* `PATCH /api/products/:id` - Update information of an existing product
* `DELETE /api/products/:id` - Remove a product from the database

### `reviews`
* `POST /api/reviews` - Create a new review, save its information in the database
* `PATCH /api/reviews/:id` - Update information of an existing review
* `DELETE /api/reviews/:id` - Remove a review from the database

### `likes`
* `POST /api/likes` - Like a product or store
* `DELETE /api/likes/:id` - Remove a like