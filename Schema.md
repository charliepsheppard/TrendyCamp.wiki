# Postgres Database Schema

## `Users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* indexed on `email, unique: true`
* indexed on `session_token, unique: true`
* `has_many reviews`
* `has_many bookings`

## `Bookings`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign_key |
| `spot_id`    | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `Users`
* `spot_id` references `Spots`
* indexed on `user_id`
* indexed on `spot_id`
* `belongs_to user`
* `belongs_to spot`

## `Reviews`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `star_rating` | integer   | not null                       |
| `author_id`   | integer   | not null, indexed, foreign_key |
| `spot_id`     | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `author_id` references `Users`
* `spot_id` references `Spots`
* indexed on `author_id`
* indexed on `spot_id`
* `belongs_to author`
* `belongs_to spot`
