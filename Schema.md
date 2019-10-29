# Schema
## `Users`
| **column name**    | **data type** | **details**                            |
|--------------------|---------------|----------------------------------------|
| `id`               | integer       | not null, indexed, unique, primary key |
| `username`         | string        | not null, indexed, unique              |
| `email`            | string        | not null, indexed, unique              |
| `password_digest`  | string        | not null                               |
| `session_token`    | string        | not null, indexed, unique              |
| `created_at`       | datetime      | not null                               |
| `updated_at`       | datetime      | not null                               |
## `Posts`
| **column name**  | **data type**  | **details**                            |
|------------------|----------------|----------------------------------------|
| `id`             | integer	    | not null, indexed, unique, primary key |
| `post_body`      | text           | not null                               |
| `author_id`      | integer        | not null, indexed, foreign key (user)  |
| `created_at`     | datetime       | not null                               |
| `updated_at`     | datetime       | not null                               |
## `Likes`
| **column name**  | **data type** | **details**                             |
|------------------|----------------|-----------------------------------------|
| `id`             | integer        | not null, indexed, unique, primary key  |
| `liker_id`       | integer        | not null, indexed, foreign key \(user\) |
| `post_id`        | integer        | not null, indexed, foreign key          |
| `created_at`     | datetime       | not null                                |
| `updated_at`     | datetime       | not null                                |
* index on [:liker_id, :post_id], unique: true
## `Reblogs`
| **column name**   | **data type**  | **details**                             |
|-------------------|----------------|-----------------------------------------|
| `id`              | integer        | not null, indexed, unique, primary key  |
| `reblogger_id`    | integer        | not null, indexed, foreign key \(user\) |
| `post_id`         | integer        | not null, indexed, foreign key          |
| `created_at`      | datetime       | not null, indexed                       |
| `updated_at`      | datetime       | not null, indexed                       |
* index on [:reblogger_id, :post_id, :created_at], unique: true
## `Follows`
| **column name**  | **data type** | **details**                              |
|------------------|----------------|-----------------------------------------|
| `id`             | integer        | not null, indexed, unique, primary key  |
| `follower_id`    | integer        | not null, indexed, foreign key \(user\) |
| `followed_id`    | integer        | not null, indexed, foreign key \(user\) |
| `created_at`     | datetime       | not null                                |
| `updated_at`     | datetime       | not null                                |
* index on [:follower_id, :followed_id], unique: true
## `Notes` 
| **column name**       | **data type** | **details**                              |
|-----------------------|----------------|-----------------------------------------|
| `id`                  | integer        | not null, indexed, unique, primary key  |
| `note_body`           | text           | not null                                |
| `note_writer_id`      | integer        | not null, indexed, foreign key \(user\) |
| `post_id`             | integer        | not null, indexed, foreign key          |
| `created_at`          | datetime       | not null                                |
| `updated_at`          | datetime       | not null                                |
## `Messages` 
| **column name**       | **data type** | **details**                              |
|-----------------------|----------------|-----------------------------------------|
| `id`                  | integer        | not null, indexed, unique, primary key  |
| `message_body`        | text           | not null                                |
| `message_writer_id`   | integer        | not null, indexed, foreign key \(user\) |
| `message_receiver_id` | integer        | not null, indexed, foreign key \(user\) |
| `anonymous`           | boolean        | not null, in: {true, false}             |
| `created_at`          | datetime       | not null                                |
| `updated_at`          | datetime       | not null                                |
## `Tags`
| **column name**       | **data type**  | **details**                             |
|-----------------------|----------------|-----------------------------------------|
| `id`                  | integer        | not null, indexed, unique, primary key  |
| `tag_body`            | string         | not null                                |
| `tagger_id`           | integer        | not null, indexed, foreign key \(user\) |
| `post_id`             | integer        | not null, indexed, foreign key          |
| `created_at`          | datetime       | not null                                |
| `updated_at`          | datetime       | not null                                |