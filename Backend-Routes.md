# Backend Routes

## HTML
* GET / StatciPagesController#root

## API Endpoints

### Users
* GET /api/users - returns user info of account and associated profiles
* POST /api/users - create a new account

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Profiles
* GET /api/profiles - returns profiles matching user_id
* GET /api/profiles/:id - returns one profile matching current_user id
* POST /api/profiles - create a new profile only when logged in
* PATCH /api/profiles/:id - update a profile, only when logged in
* DELETE /api/profiles/:id - delete a profile, only when logged in


### Movies
* GET /api/movies - returns relevant movies with only title, image, filtered by search
* GET /api/movies/:id - returns one movie with more specific details, such as runtime, video_url, etc
* GET /api/genre/:genre_id/movies - returns movies of a specified genre
* GET /api/watchlist/:watchlist_id/movies - returns one movie with more specific details, such as runtime, video_url, etc

### GenreLinks
* POST /api/genre_links - add a genre to a movie
* DELETE /api/genre_links - remove genre from a movie

### Likes
* POST /api/:movie_id/likes - like a movie
* DELETE /api/:movie_id/likes - remove a like from a movie

### Watchlist
* POST /api/movies/:movie_id/watchlists - add a movie to your watchlist
* DELETE /api/movies/:movie_id/watchlists - remove a movie to your watchlist



