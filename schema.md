### `users`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`birthdate` | date  | not null
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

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

belongs_to:
* user 

### `boards` 


column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`owner_id` | integer | not null, indexed, foreign_key
`title` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

belongs_to:
* user

has_many:
* pins

### `follows`

column name | data type | details
-- | -- | --
`id` | integer | not ull, indexed
`follower_id` | integer | not null, indexed, foreign_key
`follewee_id` | integer | not null, indexed, foreign_key
`created_at` | datetime | not null
`update_at` | datetime | not null

belongs_to: 
* user

### `board_pins`

column name | data type | details
-- | -- | --
`id` | integer | not ull, indexed
`board_id` | integer | not null, indexed, foreign_key
`pin_id` | integer | not null,indexed, foreign_key
`created_at` | datetime | not null
`update_at` | datetime | not null



















