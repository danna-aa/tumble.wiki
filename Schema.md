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

## `Likes`

## `Reblogs`

## `Follows`

## `Notes` 

## `Tags`