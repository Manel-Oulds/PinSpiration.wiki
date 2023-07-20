# HTML
`GET / - StaticPagesController#frontend_index`

# API Endpoints


## `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

## `users`
* `GET /api/users/:id` - show user
* `POST /api/users` - create user
* `PATCH /api/users/:id` - edit user

## `pins`
* `GET /api/pins` - pins index
* `GET /api/pins/:id` - show pin
* `POST /api/pins` - create pin
* `PATCH /api/pins/:id` - edit pin
* `DELETE /api/pins/:id` - delete pin

## `boards`
* `GET /api/boards/:id` - return specific board
* `POST /api/boards` - create board
* `PATCH /api/boards/:id` - edit board
* `DELETE /api/boards/:id` - delete board

## `follows`
* `POST /api/users/:id/follows` - create follow

