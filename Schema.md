## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `users` connect to other `users` via `connections`
* `has_many connection`
* `has_many groups`
* `has_many posts`
* `has_many comments`
* `has_many replies`
* `has_many likes`
* `has_one profile`

## `groups`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign_key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `belongs_to user`
* `users` connect to `groups` via `connections`


## `posts`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign_key, indexed |
| `group_id`    | integer   | not null, foreign_key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `group_id` references `groups`
* `belongs_to user`
* `belongs_to group`

## `comments`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign_key, indexed |
| `group_id`    | integer   | not null, foreign_key, indexed |
| `post_id`     | integer   | not null, foreign_key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `group_id` references `groups`
* index on `[:post_id, user_id], unique: true`
* index on `[:post_id, group_id], unique: true`
* `belongs_to user`
* `belongs to group`
* `belongs_to post`

## `replies`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign_key, indexed |
| `group_id`    | integer   | not null, foreign_key, indexed |
| `comment_id`  | integer   | not null, foreign_key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `group_id` references `groups`
* `comment_id` refrences `comments`
* index on `[:comment_id, user_id], unique: true`
* index on `[:comment_id, group_id], unique: true`
* `belongs_to user`
* `belongs to group`
* `belongs_to comment`

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign_key, indexed |
| `group_id`    | integer   | not null, foreign_key, indexed |
| `post_id`     | integer   | not null, foreign_key, indexed |
| `comment_id`  | integer   | not null, foreign_key, indexed |
| `reply_id`    | integer   | not null, foreign_key, indexed |
| `emoji`       | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `group_id` references `groups`
* `post_id` refrences `posts`
* `comment_id` refrences `comments`
* `reply_id` refrences `replies`
* index on `[:reply_id, user_id], unique: true`
* index on `[:reply_id, group_id], unique: true`
* index on `[:reply_id, post_id], unique: true`
* index on `[:reply_id, comment_id], unique: true`
* `belongs_to user`
* `belongs to group`
* `belongs to post`
* `belongs_to comment`
* `belongs to reply`

## `connections`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | integer   | not null, foreign_key, indexed |
| `connection_id` | integer   | not null, foreign_key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `user_id` references `users`
* `connection_id references` `users` or `groups`
* `users` connect to `groups` or other `users` via `connections`

# Version 1.1 | Active Records Relationship
![v1.1](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.1/ConnectIn%20Active%20Records%2001.png)
![v1.1](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.1/ConnectIn%20Active%20Records%2002.png)
![v1.1](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.1/ConnectIn%20Active%20Records%2003.png)

# Version 1.0 | Active Records Relationship
![ConnectIn Active Records Relationship Model](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.0/ConnectIn%20Active%20Records%2001.png)
![ConnectIn Active Records User -> Post | User -> Group -> Post](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.0/ConnectIn%20Active%20Records%2002.png)
![ConnectIn Active Records](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.0/ConnectIn%20Active%20Records%2003.png)