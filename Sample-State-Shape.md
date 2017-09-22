```js

{
  ui: {
    player: {
      currentTrack: 9,
      state: 'play',
      secondsElapsed: 96     // time elapsed on current track in seconds
      queue: [4, 8, ...],    // queue[0] is next queued track
      history: [49, 2, ...]  // history[0] is most recently played track
    }
    feature: {
      featuredPerformers: [1, 6, ...], // performers featured in performer explore view
      featuredComposers: [27, 4, ...], // albums displayed on composer explore view
    }
    loading: false
  }
  entities: {
    playlists: {
      92: {
        id: 92,
        title: 'Classical Music to Snooze To',
        tracks: [91, 29, ...],
        user: 1
      }, ...
    }
    tracks: {
      91: {
        id: 91,
        title: 'Piano Concerto No. 2, Mvt. I',
        url: 'https://soundcloud.com/da39a3ee5e6b4b0d3255bfef95601890afd80709/',
        album: 274
      }, ...
    }
    albums: {
      274: {
        id: 274,
        title: 'Rachmaninoff Piano Concerti 2 & 3',
        img_url: '/fd2575b94e9eae453aa826fbe1c8435caf66dca3',
        composer_id: 7,
        tracks: [284, 94, ...]
        performers: [99, 274, ...]
      }, ...
    }
    composers: {
      7: {
        id: 7,
        name: 'Sergei Rachmaninoff'
      }, ...
    }
    performers: {
      99: {
        id: 99,
        name: 'Vladimir Horowitz'
      }, ...
    }
    users: {
      2: {
        id: 2,
        username: wolfiemoz,
        topPlaylist: 99
      }
    }
  },
  session: {
    currentUser: {
      id: 1,
      username: 'sonataFarm',
      image_url: '/fd2575b94e9eae453aa826fbe1c8435caf66dca3',
      playlists: [8, 2, ...],
      followedUsers: [4, 7, ...]
    }
  },
  errors: {
    session: ["Bad username/password combination"],
    app: ["Unable to load selected track"]
  },
}

```