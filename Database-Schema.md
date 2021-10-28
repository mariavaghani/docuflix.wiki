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
| `rating`      | string    | not null, inclusion in list               |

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
| `runtime`        | integer   | not null                       |

- this table could apply either to all documentaries, where stand alone documentaries would only have a single episode, or only type "series" would have their ids show up in this table
- index on `documentary_id`

`profiles`

| column name             | data type | details                                                   |
|-------------------------|-----------|-----------------------------------------------------------|
| `id`                    | integer   | not null, primary key                                     |
| `user_id`               | integer   | not null, indexed, foreign key                            |
| `profile_name`          | string    | not null, unique in scope of user_id                      |
| `maturity_setting`      | string    | not null, inclusion in list, default all maturity ratings |
| `autoplay_next_episode` | boolean   | not null, default "true"                                  |
| `autoplay_preview`      | boolean   | not null, default "true"                                  |

- index on `user_id`, there could be only up to 5 rows for one user_id, including "guest" and "kids" profiles that are created automatically
- `maturity_setting` is the property that would filter documentaries shown to particular profile. "Kids" profile would have maturity level set up automatically
- `autoplay` properties affect whether or not documentaries would start playing automatically

`my_lists`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `profile_id`     | integer   | not null, indexed, foreign key |
| `documentary_id` | integer   | not null, indexed, foreign key |

- assuming every profile_id is unique across the entire application
- `documentary_id` should be unique in the scope of `profile_id`, one could not add more each documentary to their list more than once

`my_ratings`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `profile_id`     | integer   | not null, indexed, foreign key |
| `documentary_id` | integer   | not null, indexed, foreign key |
| `value`          | boolean   | not null, indexed, foreign key |

- a user could rate whether they like or dislike certain documentary, their search results would be updated according to the rating.
- negative rating would remove the documentary from search results


[[https://github.com/mariavaghani/docuflix/blob/main/app/assets/images/database_schema.drawio.png|alt=database_schema]]