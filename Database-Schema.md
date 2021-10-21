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
| `title`       | string    | not null                                  |
| `description` | string    | not null                                  |
| `year`        | integer   | not null                                  |
| `type`        | string    | not null, inclusion in list, series/movie |
| `rating`      | string    | not null, inclusion in list               |
| `runtime`     | integer   | not null                                  |

- `type` inclusion in list, whether it is a series or a stand alone documentary. Series would have some special display logic, since these need to list all their episodes under the card. On the other hand, we may not need this column, and treat stand alone documentaries as a series that have only one episode

- `rating` inclusion in list of ratings, these flag would filter the movies displayed to a specific profile based on their maturity level setting.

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

- index on `genre_id`
- index on `documentary_id`, this table handles many-to-many association

`episodes`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `title`          | string    | not null                       |
| `documentary_id` | integer   | not null, indexed, foreign key |
| `description`    | string    | not null                       |

- this table could apply either to all documentaries, where stand alone documentaries would only have a single episode, or only type "series" would have their ids show up in this table
- index on `documentary_id`

`profiles`

| column name             | data type | details                                                   |
|-------------------------|-----------|-----------------------------------------------------------|
| `id`                    | integer   | not null, primary key                                     |
| `user_id`               | string    | not null, indexed, foreign key                            |
| `profile_name`          | string    | not null, unique in scope of user_id                      |
| `maturity_setting`      | string    | not null, inclusion in list, default all maturity ratings |
| `autoplay_next_episode` | boolean   | not null, default "true"                                  |
| `autoplay_preview`      | boolean   | not null, default "true"                                  |

-  "Kids" profile would have maturity level set up automatically

`my_lists`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `profile_id`     | integer   | not null, indexed, foreign key |
| `documentary_id` | integer   | not null, indexed, foreign key |
| `user_id`        | integer   | not null, indexed, foreign key |


