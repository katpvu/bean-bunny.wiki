## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id  `            | bigint    | not null, primary key     |
| `username`        | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ `has_many lists`
+ `has_many ratings`

## `lists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
+ `belongs_to user`
+ `has_many list_items`

## `list_items`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `business_id` | integer   | not null, indexed, foreign_key |
| `list_id`     | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
+ `list_id` references `lists`
+ `business_id` references `business`
+ `belongs_to list`
+ index on `[:list_id, :business_id], unique: true` (business can only be added to a list once)

## `ratings`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign_key |
| `rating`      | integer   | not null                       |
| `comment`     | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
+ `belongs_to user`
+ `belongs_to business`
+ `user_id` references `users`
+ `business_id` references `businesses`
+ index on `[:user_id, :business_id], unique: true` (user can only review a business once)

## `businesses`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | bigint    | not null, primary key |
| `name`           | string    | not null              |
| `business_hours` | string    | not null              |
| `address`        | string    | not null              |
| `yelp_rating`    | integer   | not null              |
| `bean_rating`    | integer   |                       |
| `lat`            | float     | not null              |
| `lng`            | float     | not null              |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |
+ `has_many ratings`
