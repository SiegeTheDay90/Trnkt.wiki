# Backend Routes

## API Endpoints
### `users`
* `POST /api/users` - Create up a new user, save their information in the database
* `GET /api/users/:userId` - Return a user object
* `PATCH /api/users/:userId` - Update information of an existing user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `products`
* `GET /api/products` - Returns products matching a given criteria
* `GET /api/products/:productId` - Returns a product object
* `POST /api/products` - Create a new product, save its information in the database
* `PATCH /api/products/:productId` - Update information of an existing product
* `DELETE /api/products/:productId` - Remove a product from the database