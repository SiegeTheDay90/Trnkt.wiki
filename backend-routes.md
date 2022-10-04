# Backend Routes

## API Endpoints
### `users`
* `POST /api/users` - Create up a new user, save their information in the database
* `GET /api/users/:userId` - Return a user object
* `PATCH /api/users/:userId` - Update information of an existing user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `shops`
* `GET /api/shops` - Returns shops matching a given criteria
* `GET /api/shops/:shopId` - Returns a shop object
* `POST /api/shops` - Create a new shop, save its information in the database
* `PATCH /api/shops/:shopId` - Update information of an existing shop
* `DELETE /api/shops/:shopId` - Remove a shop from the database

### `products`
* `GET /api/products` - Returns products matching a given criteria
* `GET /api/products/:productId` - Returns a product object
* `POST /api/products` - Create a new product, save its information in the database
* `PATCH /api/products/:productId` - Update information of an existing product
* `DELETE /api/products/:productId` - Remove a product from the database

### `reviews`
* `GET /api/reviews?` - Returns reviews matching a given criteria
* `GET /api/reviews/:reviewId` - Returns a review object
* `POST /api/reviews` - Create a new review, save its information in the database
* `PATCH /api/reviews/:reviewId` - Update information of an existing review
* `DELETE /api/reviews/:reviewId` - Remove a review from the database

### `likes`
* `POST /api/likes` - Like a product or store
* `DELETE /api/likes/:id - Remove a like