# Backend Routes
## HTML
 * GET / StaticPagesController#root
## API Endpoints
### `users`
* GET /api/users - returns current user's information
* POST /api/users - sign up
* DELETE /api/users - deletes current user
* GET /api/users/:user_id - returns username and public playlists
### `artists`
* GET /api/artists/?q=\<query> - returns relevant artists matching search query by name
* GET /api/artists/:id - returns artist
### `songs`
* GET /api/songs/?q=\<query> - returns relevant songs matching search query by name
* GET /api/songs/:id - returns song
### `albums`
* GET /api/albums/?q=<query> - returns relevant songs matching search query by name
* GET /api/albums/:id - returns album
### `playlists`
* GET /api/playlists - returns current user's playlists
* GET /api/playlists/?q=<query> - returns relevant playlists matching search query by name
* GET /api/playlists/:user_id - returns public playlists associated with `user_id`
* PATCH /api/playlists/:playlist_id - Edits current user's selected playlist
* DELETE /api/playlists/:playlist_id - deletes playlist by id, provided current user is the creator
