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
+ index on `[:user_id, :title], unique: true` (user can only have 1 list of that title)

## `list_items`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |
| `business_yelp_id` | string    | not null, indexed              |
| `list_id`          | integer   | not null, indexed, foreign_key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
+ `list_id` references `lists`
+ `belongs_to list`
+ index on `[:list_id, :business_yelp_id], unique: true` (business can only be added to a list once)

## `ratings`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `business_yelp_id` | string    | not null, indexed              |
| `business_id`      | integer   | not null, indexed, foreign key |
| `rating`           | integer   | not null                       |
| `comment`          | string    |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
+ `belongs_to user`
+ `user_id` references `users`
+ index on `[:user_id, :business_id], unique: true` (user can only review a business once)

## `businesses`
| column name              | data type | details               |
|--------------------------|-----------|-----------------------|
| `id`                     | bigint    | not null, primary key |
| `business_yelp_id`       | string    | not null, indexed     |
| `image_url`              | string    | not null              |
| `name`                   | string    | not null              |
| `yelp_rating`            | float     | not null              |
| `location`               | json      | not null, default: {} |
| `coordinates`            | json      | not null, default: {} |
| `additional_photos_urls` | text      | not null, default: [] |
| `price`                  | string    |                       |
| `hours`                  | json      | default: {}           |
| `phone_number`           | string    |                       |
| `created_at`             | datetime  | not null              |
| `updated_at`             | datetime  | not null              |
+ `has_many ratings`
