# HTML 
+ `GET` / StaticPagesController#root
# API Endpoints
### `users`
+ `GET /api/users` - returns the user information of displayed workouts
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `workouts`
+ `GET /api/workouts/:id` - returns workouts
+ `POST /api/workouts` - creates a workout
+ `PATCH /api/workouts/:id` - edit a workout
+ `DELETE /api/workouts/:id` - remove a workout

### `comments`
+ `POST /api/comments` - comment on a workout
+ `DELETE /api/comments/:id` - remove comment

### `likes`
+ `POST /api/likes` - like a workout
+ `DELETE /api/likes/:id` - unlike a workout