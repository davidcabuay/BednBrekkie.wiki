# Postgres Database Schema

## `users`
| **column name**   | **data type** | **details**               |
|:------------------|:-------------:|:--------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |         
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
  
## `listings`
|  **column name**  | **data type** | **details**                    |
|:------------------|:-------------:|:-------------------------------|
| `id`              | bigint        | not null, primary key          |
| `host_id`         | bigint        | not null, indexed, foreign key |
| `price`           | integer       | not null                       |
| `title`           | string        | not null                       |
| `description`     | text          | not null                       |
| `address`         | string        | not null                       |
| `city`            | string        | not null                       |
| `country`         | string        | not null                       |
| `num_of_guests`   | integer       | not null                       |
| `num_of_bedrooms` | integer       | not null                       |
| `num_of_beds`     | integer       | not null                       |
| `num_of_baths`    | integer       | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `chirp_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `chirp_id` references `chirps`
+ index on `[:chirp_id, :user_id], unique: true`
+ `belongs_to chirp`
+ `belongs_to user`