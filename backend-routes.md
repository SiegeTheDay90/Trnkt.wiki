# Backend Routes

## API Endpoints
### `users`
* `POST /api/users` - Create up a new user, save their information in the database
* `GET /api/users/:user_id` - Return a user object
* `PATCH /api/users/:user_id` - Update information of an existing user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `shops`
* `GET /api/shops` - Returns shops matching a given criteria
* `GET /api/shops/:shop_id` - Returns a shop object
* `POST /api/shops` - Create a new shop, save its information in the database
* `PATCH /api/shops/:shop_id` - Update information of an existing shop
* `DELETE /api/shops/:shop_id` - Remove a shop from the database

### `products`
* `GET /api/products` - Returns products matching a given criteria
* `GET /api/products/:product_id` - Returns a product object
* `POST /api/products` - Create a new product, save its information in the database
* `PATCH /api/products/:product_id` - Update information of an existing product
* `DELETE /api/products/:product_id` - Remove a product from the database

### `reviews`
* `GET /api/reviews?` - Returns reviews matching a given criteria
* `GET /api/reviews/:review_id` - Returns a review object
* `POST /api/reviews` - Create a new review, save its information in the database
* `PATCH /api/reviews/:review_id` - Update information of an existing review
* `DELETE /api/reviews/:review_id` - Remove a review from the database

### `likes`
* `POST /api/likes` - Like a product or store
* `DELETE /api/likes/:like_id - Remove a like