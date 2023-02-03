# Postgres Database Schema

## `users`
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `f_name`          | string    | null                      |
| `l_name`          | string    | null                      |
| `profile_pic`     | bytea     | null                      |
| `bio`             | text      | null                      |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `stories`
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author`      | string    | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `story`       | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `comments`
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `commentor`   | string    | not null, indexed, foreign key |
| `comment`     | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `photos`
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `story_id`    | integer   | not null, indexed, foreign key |
| `url`         | string    | not null                       |
| `caption`     | string    | null                           |
| `credit`      | string    | null                           |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `claps`
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `story_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `tags`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `story_tags`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `story_id`    | integer   | not null, foreign key |
| `tag_id`      | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at`  | datetime  | not null              |