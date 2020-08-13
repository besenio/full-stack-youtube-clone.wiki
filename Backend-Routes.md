## API Endpoints

### `users`
* `GET /api/users`
  * fetch user profile
* `POST /api/users`
  * create user - sign up

### `session`
* `POST /api/session`
  * create session - sign in
* `DELETE /api/session`
  * delete session - sign out

### `videos`
* `GET /api/videos`
  * fetch videos
* `POST /api/videos`
  * create video
* `PATCH /api/videos/:id`
  * update video
* `DELETE /api/videos/:id`
  * delete video

### `likes`
* `POST /api/videos/:video_id/likes`
  * create video like or dislike
* `PATCH /api/likes/:id`
  * update video like or dislike
* `DELETE /api/likes/:id`
  * delete video like or dislike

### `comments`
* `POST /api/videos/:video_id/comments`
  * create video comment
* `PATCH /api/comments/:id`
  * update video comment
* `DELETE /api/comments/:id`
  * delete video comment
