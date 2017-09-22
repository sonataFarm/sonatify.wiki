## Functional Component Hierarchy
* ```Root```
  * ```App```
    * ```MainPage```
    * ```LandingPage```

## MainPage
  * ```LeftSidebar```
    * ```MenuList```
    * ```PlaylistList type="text"```
      * ```PlaylistListItems type="text"```
    * ```NewPlaylist```
      * ```NewPlaylistForm (modal)```
  * ```RightSidebar```
    * ```FollowedUserList```
  * ```MainNavBar```
    * ```HistoryButtons```
    * ```SearchBar```
    * ```UserBar```
      * ```Avatar```
      * ```UserInfo```
      * ```UserMenu```
  * ```Player```
    * ```CurrentTrackContainer```
      * ```CurrentTrackPicture```
      * ```CurrentTrackInfo```
    * ```PlayerMain```
      * ```PlayerButtons```
      * ```ProgressBarContainer```
        * ```Time```
        * ```ProgressBar```
  * ```MainContent```
    * ```one of:```
      * ```Explore```
      * ```PlaylistDetail```
      * ```UserDetail```
      * ```SearchResults```

### Explore
  * ```AlbumList```
    * ```AlbumListItems```

### PlaylistDetail
  * ```PlaylistDetailHeader```
  * ```TrackList ordered="true"```
    * ```TrackListItems```

### UserDetail
  * ```UserHeader```
  * ```PlaylistList type="image"```
    * ```PlaylistListItems type="image"```

### SearchResults
  * ```TrackList ordered="false"```
    * ```TrackListItems```

## LandingPage
  * ```LandingNavBar```
    * ```Logo```
    * ```Menu```
      * ```MenuItems```
    * ```Action```
      * ```ActionItems```