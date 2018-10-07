# Frontend
## Component Organization
* ```Root```
  - ```App```
    * ```Sidebar```
      - Contains links and spotify logo
    * ```MainContent```
      - Contains information based on current query (song, artist, playlist, etc.)
    * ```Footer```
      - Contains song information and controls

Re-usable components will be contained within a ```reusable_components``` directory under the ```App``` (optional)

---
## Routes
* `/signup`
  - `SessionForm`
* `/login`
  - `SessionForm`
* `/browse`
  - Splash
* `/browse/featured`
  - Displays featured playlist, `FeaturedPlaylistsIndex`
* `/browse/genres`
  - Displays various genres, `GenresIndex`
  - `onClick` redirects to `view/{genre}`
    * Displays tailored playlists, `GeneratedGenrePlaylistsIndex`
    * `onClick` redirects to `/playlist/:playlist_id`
* `/browse/discover`
  - Displays various songs, `DiscoverSongIndex`
  - `onClick`, plays song
* `/collection/tracks`
  - Displays saved songs, `UserSavedSongs`
* `/collection/playlists`
  - Displays followed playlists, `FollowedPlaylistsIndex`
  - `onClick` redirects to `/playlist/:playlist_id`
* `/collection/artists`
  - Displays followed artists, `FollowedArtistsIndex`
  - `onClick` redirects to `/artists/:artist_id`
* `/collection/albums`
  - Displays saved albums, `UserSavedAlbums`
  - `onClick` redirects to `/albums/:album_id`
* `/search`
  - `SearchForm`
  - `onSubmit` displays links to search results pertaining to artists, songs, albums, etc. with query