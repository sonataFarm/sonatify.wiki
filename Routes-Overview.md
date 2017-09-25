## Frontend Routes:

```js
GET /                // homepage if logged-in; else landing page
GET /login
GET /signup
GET /explore        
GET /radio         
GET /playlists/:id  // playlist show page
GET /users          // users index
GET /users/:id      // user show page
```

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