## HTML

* `GET /` `StaticPagesController`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns information about a particular user
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `documentaries`

* `GET /api/documentaries` - returns relevant documentaries, based on user ratings & maturity settings
* `GET /api/documentaries/:id` - returns a documentary

### `genres`

* `GET /api/genres` - returns array of genres
* `GET /api/genres/:id` - returns a genre

### `episodes`

* `GET /api/documentaries/:id/episodes` - returns all episodes for a documentary
* `GET /api/episodes/:id` - returns an episode

### `profiles`

* `GET /api/users/:id/profiles` - returns all profiles for a user
* `GET /api/profiles/:id` - returns a profile
* `POST /api/users/:id/profiles` - creates a profile for a user
* `PATCH /api/profiles/:id` - updates a profile
* `DELETE /api/profiles/:id` - deletes a user's profile

### `my_lists`

* `POST /api/my-lists` - adds a documentary to the list
* `DELETE /api/my-lists/:id` - removes a documentary from the list 

### `my_lists`

* `POST /api/ratings` - adds a rating to user profile ratings
* `PATCH /api/ratings/:id` - changes a rating
* `DELETE /api/ratings/:id` - removes a rating from the profile 