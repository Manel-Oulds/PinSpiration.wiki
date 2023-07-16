# Users

column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, indexed, unique
birthdate | date  | not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

has_many: 
* pins
* uploaded images
* boards 
* followers 
* comments
* likes

# Pins


column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, indexed
board_id | integer | 
title | string | not null
description | string |  
created_at | datetime | not null
updated_at | datetime | not null

belongs_to:
* user 
* board

has_many:
* comments
* likes

# Board 


column name | data type | details
-- | -- | --
id | integer | not null, primary key
owner_id | integer | not null, indexed
title | string | not null
created_at | datetime | not null
updated_at | datetime | not null

belongs_to:
* user

has_many:
* pins

# Followers

id | integer | not null, primary key
-- | -- | --
id | integer | not ull, indexed
follower_id | integer | not null, indexed
created_at | datetime | not null
update_at | datetime | not null

belongs_to: 
* user

# Comments

id | integer | not null, primary key
-- | -- | --
id | integer | not ull, indexed
user_id | integer | not null, indexed
pin_id | integer | not null, indexed
created_at | datetime | not null
update_at | datetime | not null

belongs_to:
* user
* pin

# Likes

id | integer | not null, primary key
-- | -- | --
id | integer | not ull, indexed
user_id | integer | not null, indexed
pin_id | integer | not null, indexed
created_at | datetime | not null
update_at | datetime | not null

belongs_to:
* user
* pin

















