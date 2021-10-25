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

* `GET /api/documentaries` - returns relevant chirps (filtered by `data`/`params`, selectors on frontend)
* `GET /api/documentaries/:id` - returns a documentary

### `genres`

* `GET /api/genres` - returns array of genres
* `GET /api/genres/:id` - returns a genre

### `episodes`

* `GET /api/documentaries/:id/episodes` - returns all episodes for a documentary
* `GET /api/episodes/:id` - returns an episode

### `profiles`
### my_lists`