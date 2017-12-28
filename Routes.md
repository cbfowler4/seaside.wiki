Routes

## Front End
```
/login
/signup
/welcome - main intro page
/search - search/maps/listings page
/rooms/:room_id - room show page
/rooms/new - create new room
/users/:user_id - user profile page
```
## Back End

### Users
```
GET /api/user/:id - user profile show page
POST /api/users/ - sign up
```

### Session
```
POST /api/session/ - login
DELETE /api/session/ - logout
```

### Rooms
```
GET /api/rooms/:id - room show page
GET /api/rooms - filtered search results
POST /api/rooms - create new room listing
PATCH /api/rooms/:id - edit a room listing
DELETE /api/rooms/:id - delete a room listing
```

### Bookings
```
GET /api/rooms/:id/bookings - get bookings for a room
GET /api/user/:id/bookings - get all bookings for a user
POST /api/rooms/:id/bookings - request booking for a room
DELETE /api/bookings/:id - cancel booking
PATCH /api/bookings/:id - approve/deny/edit a booking
```

### Reviews
```
GET /api/rooms/:id/reviews - get all reviews for a room
GET /api/users/:id/reviews - get all reviews for a user
POST /api/rooms/:id/reviews - create review for a room
POST /api/users/:id/reviews - create review for a user
DELETE /api/reviews/:id - delete comment (admin)
PATCH /api/reviews/:id - edit review
```