## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns user info by id
* `POST /api/users` - creates a new user
* `PATCH /api/users/:id` - updates an existing user's info
* `DELETE /api/users/:id` - deletes a user
### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `stories`
* `GET /api/stories` - returns a list of stories
* `GET /api/stories/:id` - returns a single story by id
* `POST /api/stories` - creates a new story
* `PATCH /api/stories/:id` - updates an existing story
* `DELETE /api/stories/:id` - deletes a story
### `comments`
* `GET /api/comments/:id/` - returns comment 
* `POST /api/comments/:id/` - creates a new comment
* `PATCH /api/comments/:id` - updates an existing comment
* `DELETE /api/comments/:id` - deletes a comment
### `Photos`
* `GET /api/photos` - returns a list of all photos
* `GET /api/photos/:id` - returns a single photo by id
* `POST /api/photos` - adds a new photo
* `DELETE /api/photos/:id` - deletes a photo

### `Claps`
* `GET /api/story/:id/claps` - returns claps for an story
* `POST /api/story/:id/claps` - adds a clap to an story
* `DELETE /api/story/:id/claps/:id` - deletes a clap from an story

### `Tags`
* `GET /api/tags` - returns a list of all tags
* `GET /api/story/:id/tags` - returns tags for an story
* `POST /api/story/:id/tags` - adds a tag to an story
* `DELETE /api/story/:id/tags/:id` - deletes a tag from an story

 
