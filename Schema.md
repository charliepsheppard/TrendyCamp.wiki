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



