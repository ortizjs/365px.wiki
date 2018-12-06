**# Fullstack project Database Schema**

**## `users`**
**column name       | data type | details**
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

- index on username, unique true.
- index on season_token, unique_true
- has many photos 
- has many likes through photos 
- has many comments through photos 

**## `photos`**
**column name       | data type | details**
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`content`         | string    | not null
`category`        | string    | not null, indexed, foreign_key
`photographer_id` | string    | not null, indexed, unique ##users
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- photographer_id references user 
- index on photographer_id, unique true
- index on category 
- has many likes 
- has many comments 


**## `likes`**
**column name       | data type | details**
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | string    | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, foreign_key, unique true 
- index on photo_id, foreign_key, unique_true
- belongs to photo 


**## `comments`**
**column name       | data type | details**
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | string    | not null, indexed, foreign_key
`body`            | string    | not null
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, unique true
- index on photo_id, unique_true
- belongs to photo 

**## `tags`**
**column name       | data type | details**
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`user_id`         | integer   | not null, indexed, foreign_key
`photo_id`        | string    | not null, indexed, foreign_key
`created_at`      | datetime  | not null
`modified_at`     | datetime  | not null

- index on user_id, unique true
- index on photo_id, unique_true
- belongs to photo
