## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `channels`
* `GET /api/users/channels` - returns all channels that a user blongs to
* `GET /api/channels/:id` - returns a channel (and its messages)
* `POST /api/channels/message/:id` - creates a channel
* `PATCH /api/channels/message/:id` - edit a channel
* `DELETE /api/channels/message/:id` - remove a channel

### `messages`
* `GET /api/message/:id` - returns messages
* `POST /api/messages` - creates a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message