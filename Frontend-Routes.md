# Frontend Routes

Components Tree:
* Root
   * App
       * NavBar
          * NavMovieLinks (Home, Movies, TV Shows, Recently Added, My List)
          * NavProfileLinks (Search Bar - hidden, expand on icon click; Profile Icon)
            * Profile Menu (render on hover)
       * (main components)
       * Footer
--------------------
Main Components defined in App: 

* /
  * Homepage
* /signin
  * SessionForm
* /signup
  * NewUserForm
* /users/:userId/profiles
  * Profiles
* /users/:userId/profiles/manage
  * ProfileForm
* /profiles/:profileId/browse
  * Browse
  * MovieLists
      * MovieListItem
* /browse/movies/movieId
  * MovieItemDetails
      * MovieClipPlayback
* /browse/movies/movieId/play
  * MoviePlayback
* /search/{search_query}
  * MovieLists
      * MovieListItem
* /search/{search_query}/movieId
    * MovieItemDetails
      * MovieClipPlayback
