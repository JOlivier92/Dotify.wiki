# Backend Routes
---
## HTML
 * `GET / StaticPagesController#root`
---
## API Endpoints
### `users`
* `GET /api/users` - Returns current user's information
* `POST /api/users` - Sign up
* `DELETE /api/users` - Deletes current user
* `GET /api/users/:user_id` - Returns  public playlists of selected user
* `POST /api/users/:user_id` - Creates a follow from current user to selected user
### `artists`
* `GET /api/artists/?q=<query>` - Returns relevant artists matching search query by name
* `GET /api/artists/:artist_id` - Returns artist
* `POST /api/artists/:artist_id` - Creates a follow from current user to selected artist

### `songs`
* `GET /api/songs/?q=<query>` - Returns relevant songs matching search query by name
* `GET /api/songs/:song_id` - Returns song
* `POST /api/songs/:song_id` - Saves selected song to current user's library

### `albums`
* `GET /api/albums/?q=<query>` - Returns relevant songs matching search query by name
* `GET /api/albums/:album_id` - Returns selected album
* `POST /api/albums/:album_id` - Saves selected album to current user's library

### `playlists`
* `GET /api/playlists` - Returns current user's playlists
* `GET /api/playlists/?q=<query>` - Returns relevant playlists matching search query by name
* `GET /api/playlists/:user_id` - Returns public playlists associated with `user_id`
* `POST /api/playlists` - Creates new playlist under current user
* `POST /api/playlists/:playlist_id` - Saves selected playlist to current user's library
* `PATCH /api/playlists/:playlist_id` - Edits current user's selected playlist 
  - A form is sent with a `:song_id` to either add or delete the song to/from the current playlist
* `DELETE /api/playlists/:playlist_id` - Deletes playlist by id, provided current user is the creator
### `session`
* `POST /api/session` - Login with valid credentials
* `DELETE /api/session` - Logout current user
