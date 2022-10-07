# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `is_seller`       | boolean   | not null                  |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many likes`
+ `has_one cart`
  
## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | text      | not null                       |
| `price      `        | float     | not null                       |
| `seller_id`          | integer   | not null, indexed, foreign key |
| `store_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `seller_id` references `users`
+ index on `seller_id`
+ `belongs_to seller`
+ `store_id` references `stores`
+ index on `store_id`
+ `belongs_to store`

## `stores`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | text      | not null                       |
| `seller_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `seller_id` references `users`
+ index on `seller_id`
+ `belongs_to seller`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `likeable_id`     | integer   | not null, indexed, foreign key |           
| `likeable_type`   | string    | not null, indexed              |               
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `likeable_id` references `product_id` or `store_id`
+ index on `[:likeable_id, :likeable_type, :user_id], unique: true`
+ `belongs_to likeable`
+ `belongs_to user`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `reviewable_id`   | integer   | not null, indexed, foreign key |           
| `reviewable_type` | string    | not null, indexed              |               
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `reviewable_id` references `product_id` or `store_id`
+ index on `[:reviewable_id, :reviewable_type, :user_id], unique: true`
+ `belongs_to reviewable`
+ `belongs_to user`

## `carts`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `belongs_to user`
