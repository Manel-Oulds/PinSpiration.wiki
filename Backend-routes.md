# HTML
`GET / - StaticPagesController#frontend_index`

# API Endpoints


## `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

## `users`
* `GET /api/users/:user_id` - show user
* `GET /api/users/:user_id/follows` - show user's follows
* `POST /api/users` - create user
* `PATCH /api/users/:user_id` - edit user

## `pins`
* `GET /api/pins` - pins index
* `GET /api/pins/:pin_id` - show pin
* `POST /api/pins` - create pin
* `PATCH /api/pins/:pin_id` - edit pin
* `DELETE /api/pins/:pin_id` - delete pin

## `boards`
* `GET /api/boards/:board_id` - return specific board
* `POST /api/boards` - create board
* `PATCH /api/boards/:board_id` - edit board
* `DELETE /api/boards/:board_id` - delete board

## `follows`
* `GET /api/users/:user_id/follows` - show follows
* `POST /api/users/:user_id/follows` - 

