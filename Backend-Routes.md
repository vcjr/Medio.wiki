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
* `GET` `/api/stories/:id/responses/:response_id` - Retrieve a specific response
* `POST` `/api/stories/:id/responses` - Create a new response belonging to a story
* `POST` `/api/stories/:id/responses/:response_id` - Create a new response belonging to another response
* `PATCH` `/api/stories/:id/responses/:response_id` - Edit a response belonging to a story/response
* `DELETE` `/api/stories/:id/responses/:response_id` - Delete a response

### `applauses`

* `POST` `/api/stories/:id/applauses` - Applause a story
* `POST` `/api/stories/:id/response/:response_id/applauses` - Applause a response
* `DELETE` `/api/stories/:id/applauses` - Unapplause a story
* `DELETE` `/api/stories/:id/response/:response_id/applauses` - Unapplause a response

### `bookmarks`

* `POST` `/api/stories/:id/bookmark` - Bookmark a story
* `DELETE` `/api/stories/:id/bookmark` - Unbookmark a story

### `highlights`

* `POST` `/api/stories/:id/highlights` - Create a new highlight inside the story
* `DELETE` `/api/stories/:id/highlights/:highlight_id` - Deletes a specific highlight inside the story

### `follows`

* `POST` `/api/users/:id/follow` - Follows the user
* `DELETE` `/api/users/:id/follow` - Unfollows the user
