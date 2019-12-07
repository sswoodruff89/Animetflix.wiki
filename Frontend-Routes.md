# Frontend Routes

Components Tree:
* Root
   * App
       * NavBar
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
