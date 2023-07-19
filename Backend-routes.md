#Backend routes

## session
* POST /api/session - sign in
* DELETE /api/session - sign out

## users
* GET /api/users/:user_id - show user
* GET /api/users/:user_id/followers - show user's followers
* POST /api/users - create user
* PATCH /api/users/:user_id - edit user

## pins
* GET /api/pins - pins index
* GET /api/pins/:pin_id - show pin
* GET /api/pins/:pin_id/comments - show comments of a specific pin
* GET /api/pins/:pin_id/likes - show likes of a specific pin
* POST /api/pins - create pin
* PATCH /api/pins/:pin_id - edit pin
* DELETE /api/pins/:pin_id - delete pin

## boards
* GET /api/boards/:board_id - return specific board
* POST /api/boards - create board
* PATCH /api/boards/:board_id - edit board
* DELETE /api/boards/:board_id - delete board

## likes 
* POST /api/likes - Add a like
* DELETE /api/likes/:like_id - Unlike

## comments 
* POST /api/comments - Create a comment
* DELETE /api/comments/:comment_id - Delete a comment 
* Edit /api/comments/:comment_id - Edit a comment