# Database Schema

## users

| column name     | type   | constraints             |
|-----------------|--------|-------------------------|
| username        | string | unique, not null, index |
| password_digest | string | not null                |
| session_token   | string | not null                |

## tracks

| column name | type    | constraints     |
|-------------|---------|-----------------|
| id          | integer | primary key     |
| title       | string  | not null, index |
| url         | string  | not null        |
| album_id    | int     | not null        |

## albums

| column name | type    | constraints     |
|-------------|---------|-----------------|
| id          | integer | primary key     |
| title       | string  | not null, index |
| url         | string  | not null        |
| album_id    | int     | not null        |

## composers

| column name | type    | constraints     |
|------|---------|-----------------|
| id   | integer | primary key     |
| name | string  | not null, index |

## performers

| column name | type    | constraints     |
|------|---------|-----------------|
| id   | integer | primary key     |
| name | string  | not null, index |

## playlists

| column name | type    | constraints     |
|---------|---------|-----------------|
| id      | integer | primary key     |
| name    | string  | not null, index |
| user_id | integer | not null, index |

## playlistings

| id          | integer | primary key     |
|-------------|---------|-----------------|
| track_id    | integer | not null, index |
| playlist_id | integer | not null, index |

## credits

| column name | type    | constraints     |
|--------------|---------|-----------------|
| id           | integer | primary key     |
| performer_id | integer | not null, index |
| album_id     | integer | not null, index |