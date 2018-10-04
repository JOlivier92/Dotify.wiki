## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email `          | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
* index on username ```unique: true```
* index on session_token ```unique: true```
* index on email ```unique: true```

--- 
## `artists `
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`name  `        | string    | not null, indexed
` listens `     | integer   | not null, default 0
* index on name
---
## `songs`
column name     | data type | details
----------------|---------|-----------------------
`id `           | integer | not null, primary key
`title  `       | string  | not null, indexed
`length `       | integer | not null
`plays `        | integer | not null, default 0
`release_yr`    | integer | not null
`artist_id `    | integer | not null, indexed
`album_id `     | integer | not null, indexed, unique
`playlist_id`   | integer | not null, indexed
* index on title
* index on artist_id
* index on playlist_id
* index on album_id ```unique: true``` <br>
```artist_id``` references ```artist``` <br>
```playlist_id``` references ```playlist```<br>
```album_id``` references ```album```
--- 

## `albums`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`title  `       | string    | not null, indexed, unique
`artist_id `    | integer   | not null, indexed
`playlist_id`   | integer   | not null, indexed
`session_token` | string    | not null, indexed, unique
* index on album_id ```unique: true```
* index on playlist_id
* index on email ```unique: true```
--- 

## `playlists`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`name`          | string    | not null, indexed
`description`   | text      | not null
`creator_id  `  | integer   | not null, indexed, unique
* index on name
* index on creator_id <br>
```creator_id``` references ```users```
--- 

## `playlists_songs`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`playlist_id`   | integer   | not null, indexed
`song_id`       | integer   | not null, indexed

* index on playlist_id
* index on song_id <br>
```playlist_id``` references ```playlists``` <br>
```song_id``` references ```songs```
--- 

## `albums_songs`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`album_id`      | integer   | not null, indexed
`song_id`       | integer   | not null, indexed

* index on album_id
* index on song_id <br>
```album_id``` references ```albums``` <br>
```song_id``` references ```songs```
--- 

## `followees_followers`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed
`followee_id`   | integer   | not null, indexed

* index on follower_id
* index on followee_id <br>
```follower_id``` references ```users``` <br>
```followee_id``` references ```users```
--- 

## `playlists_followers`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed
`playlist_id`   | integer   | not null, indexed

* index on follower_id
* index on playlist_id <br>
```follower_id``` references ```users``` <br>
```playlist_id``` references ```playlists```
--- 

## `artists_followers`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed
`artist_id`     | integer   | not null, indexed

* index on follower_id
* index on artist_id <br>
```follower_id``` references ```users``` <br>
```artist_id``` references ```artists```
--- 