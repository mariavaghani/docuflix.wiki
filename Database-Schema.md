# Postgres Database Schema

`users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


- index on `username`, `unique: true`
- index on `email`, `unique: true`
- index on `session_token`, `unique: true`

`documentaries`

| column name   | data type | details                                   |
|---------------|-----------|-------------------------------------------|
| `id`          | integer   | not null, primary key                     |
| `title`       | string    | not null, indexed                         |
| `description` | string    | not null                                  |
| `year`        | integer   | not null                                  |
| `type`        | string    | not null, inclusion in list, series/movie |
| `rating`      | string    | not null, inclusion in list               |
| `runtime`     | integer   | not null                                  |

`genres`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `genre`     | string    | not null, unique      |

`documentaries_genres`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `genre_id`       | integer   | not null, indexed, foreign key |
| `documentary_id` | integer   | not null, indexed, foreign key |

`episodes`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `title`          | string    | not null                       |
| `documentary_id` | integer   | not null, indexed, foreign key |
| `description`    | string    | not null                       |

`profiles`

| column name             | data type | details                                                   |
|-------------------------|-----------|-----------------------------------------------------------|
| `id`                    | integer   | not null, primary key                                     |
| `user_id`               | string    | not null, indexed, foreign key                            |
| `profile_name`          | string    | not null, unique in scope of user_id                      |
| `maturity_setting`      | string    | not null, inclusion in list, default all maturity ratings |
| `autoplay_next_episode` | boolean   | not null, default "true"                                  |
| `autoplay_preview`      | boolean   | not null, default "true"                                  |


