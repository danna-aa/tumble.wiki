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
| **column name	** | **data type ** | **details**                            |
|------------------|----------------|----------------------------------------|
| `id`             | integer	    | not null, indexed, unique, primary key |
| `body`           | string         | not null                               |
| `author_id`      | integer        | not null, indexed, foreign key (user)  |
| `created_at`     | datetime       | not null                               |
| `updated_at`     | datetime       | not null                               |
## `Likes`
| **column name	** | **data type ** | **details**                             |
|------------------|----------------|-----------------------------------------|
| `id`             | integer        | not null, indexed, unique, primary key  |
| `liker_id`       | integer        | not null, indexed, foreign key \(user\) |
| `post_id`        | integer        | not null, indexed, foreign key          |
| `created_at`     | datetime       | not null                                |
| `updated_at`     | datetime       | not null                                |
* index on [:chirp_id, :user_id], unique: true
## `Reblogs`

## `Follows`

## `Notes` 

## `Tags`