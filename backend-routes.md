# Backend Routes

# HTML
   * `GET / StaticPagesController#root`
# API Endpoints
## `users`
   *  `GET /api/users/:id` (Show user)
   *  `POST /api/users` (Create new user)
## `session`
   *  `GET /api/session` (Login)
   *  `POST /api/session` (Logout)
## `photos`
   *  `GET /api/photos` (Photos index)
   *  `GET /api/photos/:id` (Single photo)
   *  `POST /api/photos` (Upload photo)
   *  `PATCH /api/photos` (Edit photo)
   *  `DELETE /api/photos` (Delete photo)
## `likes`
   *  `GET /api/photos/:photo_id/likes` (Single photo)
   *  `DELETE /api/photos/:photo_id/likes` (Upload photo)

## `comments`
   * `GET /api/photos/:photo_id/comments` (All comments that belong to that photo)
   * `GET /api/photos/:photo_id/comments/:id` (Individual comment)
   * `POST /api/photos/:photo_id/comments` (Add a new comment)
   * `PATCH /api/photos/:photo_id/comments/:id` (Edit individual photo comment)
   * `DELETE /api/photos/:photo_id/comments/:id` (Delete comment)

