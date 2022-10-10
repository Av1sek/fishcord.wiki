HTML

* `GET /` - `StaticPagesController#root`

API Endpoints

`session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

`users`
* `GET /api/users` - displays the user's index with all of their friends 
* `POST /api/users` - user sign up page

`servers`
* `GET /api/servers` - displays the server's index with all of its channels/users etc.
* `POST /api/servers/new` - new server page

`channels`
* `GET /api/channels/:channel_id` - channel show page
* `POST /api/channels/new` - new channel page

`messages`
* `GET /api/`