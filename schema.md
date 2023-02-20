# Postgres Database Schema

## `users`
| **column name**   | **data type** | **details**               |
|:------------------|:-------------:|:--------------------------|
| `id`              | bigint        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |         
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many listings`
  
## `listings`
| **column name**   | **data type** | **details**                    |
|-------------------|:-------------:|--------------------------------|
| `id`              |     bigint    | not null, primary key          |
| `host_id`         |     bigint    | not null, indexed, foreign key |
| `price`           |    integer    | not null                       |
| `title`           |     string    | not null                       |
| `description`     |      text     | not null                       |
| `address`         |     string    | not null                       |
| `city`            |     string    | not null                       |
| `num_of_guests`   |    integer    | not null                       |
| `num_of_bedrooms` |    integer    | not null                       |
| `num_of_beds`     |    integer    | not null                       |
| `num_of_baths`    |    integer    | not null                       |
| `created_at`      |    datetime   | not null                       |
| `updated_at`      |    datetime   | not null                       |

+ `host_id` references `users`
+ index on `host_id`
+ `belongs_to host`
  
## `reservations`
| **columnn name** | **data type** | **details**                    |
|------------------|:-------------:|--------------------------------|
| `id`             |     bigint    | not null, primary key          |
| `listing_id`     |     bigint    | not null, indexed, foreign key |
| `booker_id`      |     bigint    | not null, indexed, foreign key |
| `check_in`       |    datetime   | not null                       |
| `check_out`      |    datetime   | not null                       |
| `num_of_guests`  |    integer    | not null                       |
| `created_at`     |    datetime   | not null                       |
| `updated_at`     |    datetime   | not null                       |

+ `booker_id` references `users`  
+ `listing_id` references `listings`
+ index on `booker_id`
+ index on `listing_id`
+ `belongs_to booker`
+ `belongs_to listing`


## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |     bigint    | not null, primary key          |
| `listing_id`    |     bigint    | not null, indexed, foreign key |
| `author_id`     |     bigint    | not null, indexed, foreign key |
| `review`        |      text     | not null                       |
| `cleanliness`   |    integer    | not null                       |
| `communication` |    integer    | not null                       |
| `check_in`      |    integer    | not null                       |
| `accuracy`      |    integer    | not null                       |
| `location`      |    integer    | not null                       |
| `value`         |    integer    | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

+ `author_id` references `users`  
+ `listing_id` references `listings`
+ index on `author_id`
+ index on `listing_id`
+ `belongs_to author`
+ `belongs_to listing`
