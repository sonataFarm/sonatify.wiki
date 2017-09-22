# Routes

## API Routes
```js
* GET    /users/:id      // get users info
* GET    /users/current  // get current user's info (includes followed users)
* POST   /users          // create new user
* POST   /session        // log in
* DELETE /session        // log out
* GET    /playlists/:id  // get playlist info
* POST   /playlists      // create new playlist
* DELETE /playlists/:id  // destroy a playlist
* GET    /tracks/:id     // get track info
* GET    /albums/:id     // get album info
* GET    /composers/:id  // get composer info
* GET    /performers/:id // get performers info
```

## API Documentation

## /users

### GET /users/:id // get user info
  GET /users/1
  => {
    "1": {
      "id": 1,
      "username": "wolfiemoz",
      "playlists": [767, 296, 294, 566], // ?
      "image_url": "/fd2575b94e9eae453aa826fbe1c8435caf66dca3"
    }
  }

### GET /users/current // get current user info (includes followed users)
  GET /users/current
  => {
    "1": {
      "id": 1,
      "username": "wolfiemoz",
      "playlists": [767, 296, 294, 566], // ?
      "image_url": "/fd2575b94e9eae453aa826fbe1c8435caf66dca3",
      "followed_users": [299, 306, 690, 835]
    }
  }

### POST /users // create new user
  POST/users(
    data: {
      user: {
        username: "wolfiemoz",
        password: "symphonie123"
      }
    }
  )
  => on success:
    redirect to /users/current
  => on failure:
    respond with errors

## /session

### POST /session // log out
  POST /session(
    data: {
      user: {
        username: "wolfiemoz",
        password: "symphonie123"
      }
    }
  )
  => on success:
    redirect to /users/current
  => on failure:
    respond with errors

### DELETE /session // log out
  DELETE /session
  => on success:
    redirect to /users/current
  => on failure:
    respond with errors

## /playlists

### GET /playlists/:id // get playlist info
  GET /playlists/511
  => {
      "511": {
        "id": 511,
        "title": "Even-numbered Beethoven Symphonies",
        "tracks": [555, 338, 502, 388],
        "user_id": "298"
    }

### POST /playlists // create new playlist
  POST /playlists(
    data: {
      playlist: {
        title: "Neurotic Russians",
        user_id: 7
      }
    }
  )
  => on success:
    redirect to /playlists/:id
  => on failure:
    respond with errors

### DELETE /playlists/:id // destroy a playlist
  DELETE /playlists/72
  => on success:
    respond with empty array
  => on failure:
    respond with errors

## /tracks

### GET /tracks/:id // get track info
  GET/tracks/948
  => {
      "948": {
        "id": 92,
        "title": "Piano Concerto No. 2, Mvt. I",
        "url": "https://soundcloud.com/da39a3ee5e6b4b0d3255bfef95601890afd80709/",
        "album": 274
      }
    }

## /albums

### GET /albums/:id // get album info
  GET /albums/274
  => {
      "274": {
        "id": 274,
        "title": "Rachmaninoff Piano Concerti 2 & 3",
        "img_url": "/fd2575b94e9eae453aa826fbe1c8435caf66dca3",
        "composer_id": 7,
        "tracks": [284, 285, 286, 287],
        "performers": [99, 101, 700]
      }
    }

## /composers

### GET /composers/:id // get composer info
  GET /composers/7
  => {
      "7": {
        "id": 7,
        "name": "Ludwig Van Beethoven"
      }
    }

## /performers

### GET /performers/:id // get performer info
  GET /performers/99
  => {
      "99": {
        "id": 99,
        "name": "Martha Argerich"
      }
    }
