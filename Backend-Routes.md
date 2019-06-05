# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information along with their servers
* `POST /api/users/:id` - returns the user along with their server info
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### servers
* `GET /api/servers/:id` - returns the server along with its rooms and messages
* `POST /api/servers` - creates a new server along with its "general room"
### rooms
* `GET /api/rooms` - returns the room along with message ids
* `POST /api/rooms` - creates a new room
### posts
* `GET /api/rooms/:id/messages` - returns all messages under a room
* `POST /api/rooms/:id/messages` - creates a new post
