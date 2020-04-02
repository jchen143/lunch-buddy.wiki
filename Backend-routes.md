# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns profile information for specific user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `lunches`
+ `GET /api/lunches` - get all beers in area (will include restaurant information in this json rendering) 

### `reservations` 
+ `GET /api/reservations` - look at all the user's past reservations 
+ `POST /api/reservations` - make a new reservation 
+ `PATCH /api/reservations` - edit reservations 
+ `DELETE /api/reservations` - cancel reservations 

### `favorites`
+ `GET /api/users/:user_id/favorites` - logged in user can look at all their favorites
+ `POST /api/users/:user_id/favorites` - favorite a meal 
+ `DELETE /api/users/:user_id/favorites` - delete a meal from your favorites list