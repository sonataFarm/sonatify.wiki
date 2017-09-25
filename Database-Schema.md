# Database Schema

## Tables
* users
* playlists
* playlistings
* tracks
* albums
* composers
* performers
* credits
* follows


## users

| column name     | type   | constraints             |
|-----------------|--------|-------------------------|
| id              | integer| primary key             |
| username        | string | unique, not null, index |
| email           | string | unique, not null        |
| password_digest | string | not null                |
| session_token   | string | not null, index         |

a `user`:
* has many `playlists`
* has many `followed users`
* has many `follows`

## playlists

| column name | type    | constraints     |
|---------|---------|-----------------|
| id      | integer | primary key     |
| title   | string  | not null, index |
| user_id | integer | not null, index |

a `playlist`:
* belongs to `user`
* has many `playlistings`
* has many `tracks` (through `playlistings`)

## playlistings

| id          | integer | primary key     |
|-------------|---------|-----------------|
| track_id    | integer | not null, index |
| playlist_id | integer | not null, index |
| ord         | integer | not null, index |

a `playlisting`:
* belongs to `user`
* belongs to `track`

## tracks

| column name | type    | constraints     |
|-------------|---------|-----------------|
| id          | integer | primary key     |
| title       | string  | not null, index |
| url         | string  | not null        |
| album_id    | int     | not null        |
| ord    | int | not null

a `track`:
* belongs to `album`
* has many `playlistings`
* has many `playlists` (through `playlistings`)

## albums

| column name | type    | constraints     |
|-------------|---------|-----------------|
| id          | integer | primary key     |
| title       | string  | not null, index |
| img_url     | string  | not null        |
| composer_id | integer | not null, index |

an `album`:
* has many `tracks`
* belongs to `composer`
* has many `credits`
* has many `performers` (through `credits`)

## composers

| column name | type    | constraints     |
|------|---------|-----------------|
| id   | integer | primary key     |
| name | string  | not null, index |

a `composer`:
* has many `albums`

## performers

| column name | type    | constraints     |
|------|---------|-----------------|
| id   | integer | primary key     |
| name | string  | not null, index |

a `performer`:
* has many `credits`
* has many `albums` (through `credits`)

## credits

| column name | type    | constraints     |
|--------------|---------|-----------------|
| id           | integer | primary key     |
| performer_id | integer | not null, index |
| album_id     | integer | not null, index |
| ord | integer| not null|

a `credit`:
* belongs to `performer`
* belongs to `album`

## follows

| column name     | type   | constraints             |
|-----------------|--------|-------------------------|
| id              | integer | primary key |
| follower_id | integer | not null, index                |
| followed_user_id   | integer | not null, index         |

a `follow`:
* belongs to `follower`
* belongs to `followed user`