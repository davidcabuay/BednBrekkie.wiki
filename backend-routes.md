# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reservations`
+ `GET /api/reservations` - returns reservations index
+ `GET /api/reservations/:id` - returns reservation
+ `POST /api/reservations` - creates a reservation
+ `PATCH /api/reservations/:id` - edit a reservation
+ `DELETE /api/reservations/:id` - delete a reservation

### `reviews`
+ `GET /api/reviews` - returns reviews index
+ `GET /api/reviews/:id` - returns review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - delete a review

### `listings`
+ `GET /api/listings` - returns listings index
+ `GET /api/listings/:id` - returns listing