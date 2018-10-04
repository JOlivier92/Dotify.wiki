## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email `          | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
* index on username, unique: true
* index on session_token, unique: true
* index on email, unique: true
--- 
## `songs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null, indexed, unique
`length `      | integer | not null
` artist_id ` | integer | not null, indexed
`album_id `          | integer    | not null, indexed
`playlist_id` | integer    | not null, indexed
`session_token`   | string    | not null, indexed, unique
* index on album_id, unique: true
* index on email, unique: true
--- 
## `albums`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null, indexed, unique
`album_id `          | integer    | not null, indexed
`playlist_id` | integer    | not null, indexed
`session_token`   | string    | not null, indexed, unique
* index on album_id, unique: true
* index on playlist_id
* index on email, unique: true
--- 