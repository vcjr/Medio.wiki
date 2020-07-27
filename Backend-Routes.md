# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST` `/api/users` - For Sign Up

### `session`

* `POST` `/api/session` - Login user
* `DELETE` `/api/session` - Logout user

### `stories`

* `GET` `/api/stories` - Retrieve all stories
* `GET` `/api/stories/:id` - Retrieve a specific story
* `POST` `/api/stories` - Create a new story
* `PATCH` `/api/stories/:id` - Edit story if author
* `DELETE` `/api/stories/:id` - Delete story

### `responses`

* `GET` `/api/stories/:id/responses` - Retrieve all responses belonging to that story
* `GET` `/api/stories/:id/responses/:id` - Retrieve a specific response
* `POST` `/api/stories/:id/responses` - Create a new response belonging to a story
* `POST` `/api/stories/:id/responses/:id` - Create a new response belonging to another response
* `PATCH` `/api/stories/:id/responses/:id` - Edit a response belonging to a story/response
* `DELETE` `/api/stories/:id/responses/:id` - Delete a response

### `applauses`

### `bookmarks`

### `highlights`

### `follows`
