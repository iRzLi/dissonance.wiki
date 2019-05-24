# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information along with their servers
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### servers
* `GET /api/servers` - returns the server along with channel ids
* `POST /api/servers` - creates a new server
* `DELETE /api/servers/:id` - deletes a server
### channels
* `GET /api/channels` - returns the channel along with post ids
* `POST /api/channels` - creates a new channel
* `PATCH /api/channels` - edits a channel's name
* `DELETE /api/channels/:id` - deletes a channel
### posts
* `GET /api/posts` - returns the post along with channel id and user id along with post created and updated times
* `POST /api/posts` - creates a new post
* `PATCH /api/posts` - edits a post
* `DELETE /api/posts/:id` - deletes a post
