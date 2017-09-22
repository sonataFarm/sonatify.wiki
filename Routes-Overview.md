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
GET    /users/:id      // get user info
GET    /users/current  // get current user's info (includes followed users)
POST   /users          // create new user
POST   /session        // log in
DELETE /session        // log out
GET    /playlists/:id  // get playlist info
POST   /playlists      // create new playlist
DELETE /playlists/:id  // destroy a playlist
GET    /tracks/:id     // get track info
GET    /albums/:id     // get album info
GET    /composers/:id  // get composer info
GET    /performers/:id // get performer info
```