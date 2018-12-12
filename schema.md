# **Database Schema**

## `users`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`username`        | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`first_name`      | string    | not null
`last_name`       | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on username, unique: true
- index on session_token, unique_true

## `photos`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`image_url`       | string    | not null
`category`        | string    | not null, indexed, foreign_key
`photographer_id` | string    | not null, indexed, unique ##users
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- photographer_id references users
- index on photographer_id
- index on category 


## `follows`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | integer   | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, foreign_key, unique true 
- index on photo_id, foreign_key, unique_true
- user_id references users
- photo_id references photos


## `likes`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | string    | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, foreign_key, unique true 
- index on photo_id, foreign_key, unique_true
- user_id references users
- photo_id references photos



## `comments`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | string    | not null, indexed, foreign_key
`body`            | string    | not null
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, unique true
- index on photo_id, unique_true
- user_id references users
- photo_id references photos


## `tags`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | string    | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, unique true
- index on photo_id, unique_true
- user_id references users
- photo_id references photos

