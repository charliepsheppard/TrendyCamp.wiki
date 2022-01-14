# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

## `Users`
* `GET /api/users` - Returns user information
* `POST /api/users` - Sign up

## `Session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

## `Bookings`
* `GET /api/bookings` - Returns relevant bookings (filtered by `data`/`params`)
* `POST /api/bookings/` - Creates a booking
* `DELETE /api/bookings/:id` - Removes/Deletes a booking

## `Reviews`
* `GET /api/reviews` - Returns relevant reviews (filtered by `data`/`params`)
* `GET /api/reviews/:id` - Returns a review
* `POST /api/reviews` - Creates a review
* `PATCH /api/reviews/:id` - Edit a review
* `DELETE /api/reviews/:id` - Remove a review

## `Spots`
* `GET /api/spots` - Returns relevant spots (filtered by `data`/`params`)
* `GET /api/spots/:id` - Returns a spot
