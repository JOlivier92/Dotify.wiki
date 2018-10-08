# Dotify Schema
---
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email `          | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
* index on ```username unique: true```
* index on ```session_token unique: true```
* index on ```email unique: true```

--- 
## `artists `
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`name  `        | string    | not null, indexed
` bio `         | text      |
` plays `     | integer   | not null, default 0
* index on ```name```
---
## `songs`
column name     | data type | details
----------------|---------|-----------------------
`id `           | integer | not null, primary key
`title  `       | string  | not null, indexed
`length `       | integer | not null
`plays `        | integer | not null, default 0
`release_yr`    | integer | not null
`artist_id `    | integer | not null, indexed, foreign key
`album_id `     | integer | not null, indexed, foreign key
* index on ```title```
* index on ```artist_id```
* index on ```album_id``` <br>
```artist_id``` references ```artist```<br>
```album_id``` references ```album```
--- 

## `albums`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`title  `       | string    | not null, indexed
`artist_id `    | integer   | not null, indexed, foreign key
* index on ```artist_id``` <br>
```artist_id``` references ```artists```
--- 

## `playlists`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`name`          | string    | not null, indexed
`creator_id  `  | integer   | not null, indexed, foreign key
* index on ```name```
* index on ```creator_id``` <br>
```creator_id``` references ```users```
--- 

## `playlists_songs`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`playlist_id`   | integer   | not null, indexed, foreign key
`song_id`       | integer   | not null, indexed, foreign key

* index on ```[playlist_id, song_id]```
* index on ```[song_id, playlist_id]``` <br>
```playlist_id``` references ```playlists``` <br>
```song_id``` references ```songs```
--- 

## `followees_followers`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed, foreign key
`followee_id`   | integer   | not null, indexed, foreign key

* index on ```[follower_id, followee_id]```
* index on ```followee_id``` <br>
```follower_id``` references ```users``` <br>
```followee_id``` references ```users```
--- 

## `playlists_followers`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed, foreign key
`playlist_id`   | integer   | not null, indexed, foreign key

* index on ```[playlist_id, follower_id]```
* index on ```follower_id```<br>
```follower_id``` references ```users``` <br>
```playlist_id``` references ```playlists```
--- 

## `artists_followers`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed, foreign key
`artist_id`     | integer   | not null, indexed, foreign key

* index on ```follower_id```
* index on ```artist_id``` <br>
```follower_id``` references ```users``` <br>
```artist_id``` references ```artists```
--- 

## `albums_saves`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed, foreign key
`album_id`      | integer   | not null, indexed, foreign key

* index on ```[user_id, album_id]```
* index on ```album_id``` <br>
```follower_id``` references ```users``` <br>
```album_id``` references ```albums```
--- 

## `songs_saves`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`follower_id`   | integer   | not null, indexed, foreign key
`song_id`       | integer   | not null, indexed, foreign key

* index on ```[follower_id, song_id]```
* index on ```song_id``` <br>
```follower_id``` references ```users``` <br>
```song_id``` references ```songs```
--- 