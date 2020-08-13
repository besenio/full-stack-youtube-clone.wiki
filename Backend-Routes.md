## API Endpoints

### `users`
* `GET /api/users`
  * fetch user profile
* `POST /api/users`
  * sign up user

### `session`
* `POST /api/session`
  * sign in session
* `DELETE /api/session`
  * sign out session

### `videos`
* `GET /api/videos`
  * fetch videos
* `POST /api/videos`
  * upload video
* `PATCH /api/videos/:id`
  * edit video
* `DELETE /api/videos/:id`
  * delete video

### `likes`
* `POST /api/videos/:video_id/likes`
  * video like or dislike
* `PATCH /api/videos/:video_id/likes/:id`
  * edit video like or dislike
* `DELETE /api/videos/:video_id/likes/:id`
  * delete video like or dislike

### `comments`
* `POST /api/videos/:video_id/comments`
  * create video comment
* `PATCH /api/videos/:video_id/comments/:id`
  * edit video comment
* `DELETE /api/videos/:video_id/comments/:id`
  * delete video comment
