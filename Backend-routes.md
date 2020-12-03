## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `messages`
* `GET /api/messages` - returns relevant messages (filtered by data/params)
* `GET /api/messages/:id` - returns messages
* `POST /api/chirps` - creates a message
* `PATCH /api/messags/:id` - edit a message
* `DELETE /api/chirps/:id` - remove a message