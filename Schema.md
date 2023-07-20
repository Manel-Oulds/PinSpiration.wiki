# PinSpiration Database Schema
### `users`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email`| string | not null, indexed, unique 
`birthdate` | date  | not null
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on: `username`, unique:true
+ index on: `email`, unique:true
+ index on: `session_token`, unique:true

has_many: 
* pins
* boards 
* follows 




### `pins`


column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign_key
`title` | string | not null
`description` | string |  
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on: `user_id`, unique:true

belongs_to:
* user 

### `boards` 


column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`owner_id` | integer | not null, indexed, foreign_key
`title` | string | not null
`description` | string |  
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on: `owner_id`, unique:true

belongs_to:
* user

has_many:
* pins

### `follows`

column name | data type | details
-- | -- | --
`id` | integer | not ull, indexed
`follower_id` | integer | not null, indexed
`followee_id` | integer | not null, indexed
`created_at` | datetime | not null
`update_at` | datetime | not null

+ index on: `follower_id`
+ index on: `followee_id`

belongs_to: 
* user

### `board_pins`

column name | data type | details
-- | -- | --
`id` | integer | not ull, indexed
`board_id` | integer | not null, indexed, foreign_key
`pin_id` | integer | not null, indexed, foreign_key
`created_at` | datetime | not null
`update_at` | datetime | not null

+ index on: `board_id`
+ index on: `pin_id`



















