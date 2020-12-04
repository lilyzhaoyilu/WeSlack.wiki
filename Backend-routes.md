## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `directMessages`
* `GET /api/dmessages` - returns relevant messages (filtered by data/params)
* `GET /api/dmessage/:id` - returns messages
* `POST /api/dmessages` - creates a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message
### `channels`
* `GET /api/channels` - returns relevant messages (filtered by data/params)
* `GET /api/channels/cMessage/:id` - returns messages
* `POST /api/channels/cMessage/:id` - creates a message
* `PATCH /api/channels/cMessage/:id` - edit a message
* `DELETE /api/channels/cMessage/:id` - remove a message