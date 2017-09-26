## API Routes:

```js
GET    api/users/:id      // get user info
GET    api/users/current  // get current user's info (includes followed users)
POST   api/users          // create new user
POST   api/session        // log in
DELETE api/session        // log out
GET    api/playlists/:id  // get playlist info
POST   api/playlists      // create new playlist
PATCH  api/playlists      // edit playlist
DELETE api/playlists/:id  // destroy playlist
GET    api/tracks/:id     // get track info
GET    api/albums/:id     // get album info
GET    api/composers/:id  // get composer info
GET    api/performers/:id // get performer info
```

## Route Details

## ```/users```

### ```GET /users/:id```
Fetches user information and user's playlists:
```js
  GET /users/1
  => {
    "user": {
      "1": {
          "id": 1,
          "username": "wolfiemoz",
          "email": "wamozart@aol.com",
          "playlists": [767, 296, 294, 566], // ?
        }
    },
    "playlists": {
      //<normalized hashmap of user's playlists>
    }
  }
```

### ```GET /users/current```
Gets current user info (includes followed users):
```js
  GET /users/current
  => {
    "user": {
        "1": {
        "id": 1,
        "username": "wolfiemoz",
        "email": "wamozart@aol.com",
        "playlists": [767, 296, 294, 566], // ?
        "followed_users": [299, 306, 690, 835]
      }
    }
    "playlists": {
      // <normalized hashmap of user's playlists>
    }
    "followedUsers": {
      // <normalized hashmap of followed users>
      // (only name and image?)
    }
  }
```

### ```POST /users```
Creates new user:
```js
  POST/users(
    data: {
      user: {
        username: "wolfiemoz",
        email: "wamozart@aol.com",
        password: "symphonie123"
      }
    }
  )
  => on success:
    render /users/current
  => on failure:
    respond with errors
```

## ```/session```

### ```POST /session```
Logs in:
```js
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
```

### ```DELETE /session```
Logs out:
```js
  DELETE /session
  => on success:
    redirect to /users/current
  => on failure:
    respond with errors
```

## ```/playlists```

### ```GET /playlists/:id```
Gets playlist information:
```js
  GET /playlists/511
  => {
    "playlist":
        "511": {
          "id": 511,
          "title": "Even-numbered Beethoven Symphonies",
          "tracks": [555, 338, 502, 388],
          "user_id": "298",
          "image_url": "www.image.com"
      },
    "tracks": {
      // normalized hashmap of playlist's tracks
    }
```


### ```POST /playlists```
Creates new playlist:
```js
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
```

### ```DELETE /playlists/:id```
Destroys a playlist:
```js
  DELETE /playlists/72
  => on success:
    respond with empty array
  => on failure:
    respond with errors
```

## ```/tracks```

### ```GET /tracks/:id```
Gets track info:
```js
  GET/tracks/948
  => {
      "948": {
        "id": 92,
        "title": "Piano Concerto No. 2, Mvt. I",
        "url": "https://soundcloud.com/da39a3ee5e6b4b0d3255bfef95601890afd80709/",
        "album": 274
      }
    }
```

## ```/albums```

### ```GET /albums/:id```
Gets album info:
```js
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
```

## ```/composers```

### ```GET /composers/:id```
Gets composer info:
```js
  GET /composers/7
  => {
      "7": {
        "id": 7,
        "name": "Ludwig Van Beethoven"
      }
    }
```

## ```/performers```

### ```GET /performers/:id```
Gets performer info:
```js
  GET /performers/99
  => {
      "99": {
        "id": 99,
        "name": "Martha Argerich"
      }
    }
```
