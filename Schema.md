# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `motivation`      | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `name, unique: true`
+ index on `session_token, unique: true`

## `workouts`
| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | integer   | not null, primary key                  |
| `user_id`    | integer   | not null, indexed, foreign key         |
| `type`       | string    | not null     |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

+ `user_id` references `users`
+ index on `user_id`


## `likes`
| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | integer   | not null, primary key                  |
| `liker_id`   | integer   | not null, indexed, foreign key         |
| `workout_id` | integer   | not null, indexed, foreign key         |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

+ index on `liker-id`
+ `liker_id` references `users`
+ `workout_id` references `workout`
+ index on `[:workout_id, liker_id], unique: true`

## `comments`
| column name    | data type | details                                |
|----------------|-----------|----------------------------------------|
| `id`           | integer   | not null, primary key                  |
| `commenter_id` | integer   | not null, indexed, foreign key         |
| `workout_id`   | integer   | not null, indexed, foreign key         |
| `created_at`   | datetime  | not null                               |
| `updated_at`   | datetime  | not null                               |

+ index on `commenter_id`
+ index on `workout_id`
+ index on `[:workout_id, commenter_id], unique: true`
+ `commenter_id` references `users`
+ `workout_id` references `workout`