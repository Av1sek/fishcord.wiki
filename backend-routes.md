HTML

* `GET /` - `StaticPagesController#root`

API Endpoints

`session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

`users`
* `GET /api/users` - displays the user's index with all of their friends 
* `POST /api/users` - user sign up page
* `PATCH /api/users/:id/edit` - user edit page

`servers`
* `GET /api/servers` - displays the server's index with all of its channels/users etc.
* `POST /api/servers/new` - new server page
* `PATCH /api/servers/:id/edit` - edit server page
* `DELETE /api/servers/:id/edit` - server delete page

`channels`
* `GET /api/channels/:channel_id` - channel show page
* `POST /api/channels/new` - new channel page
* `PATCH /api/channels/:id/edit` - edit server page
* `DELETE /api/channels/:id/edit` - channel edit page

`messages`
* `GET /api/messages/:message_id` - message show
* `POST /api/messages/new` - new message page
* `PATCH /api/messages/:id/edit` - edit message page
* `DELETE /api/messages/:id/edit` - message edit page