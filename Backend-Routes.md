## `users`
+ `POST /api/users` - Sign Up

## `session`
+ `POST /api/session` - Log In
+ `DELETE /api/session` - Log Out

## `listings`
+ `GET /api/listings` - Returns all Listings (filtered by `type` and `location` query parameters)
+ `GET /api/listings/:id` - Returns a single Listing

## `reservations`
+ `GET /api/reservations` - Returns all Reservations
+ `GET /api/reservations/:location_id` - Returns all Reservations for a specific Listing
+ `POST /api/reservations/:id` - Creates a Reservation
+ `DELETE /api/reservations/:id` - Deletes a Reservation

## `locations`
+ `GET /api/locations` - Returns all Locations (filtered by `lat` and `long`)

## `category_listings`
+ `GET /api/category_listings/:listing_id` - Returns all Categories for a specific Listing

## `reviews`
+ `GET /api/reviews` - Returns all Reviews
+ `GET /api/reviews/:listing_id` - Returns all Reviews for a specific Listing
+ `POST /api/reviews/:listing_id` - Creates a Review for a specific Listing
+ `PATCH /api/reviews/:id` - Updates a Review
+ `DELETE /api/reviews/:id` - Deletes a Review