# Backend Routes

## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints 

### `users`
* `POST /api/users` sign up a new user, returns new user information 
* `PATCH /api/users/:id` edit user
* `GET /api/users/:id` view user's page, see reviews written by user and user's profile
* `DELETE /api/users/:id` delete user 

### `session`
* `POST /api/session` log in a user
* `DELETE /api/session` log out a user

### `businesses`
* `POST /api/businesses` create business page, return new business information
* `PATCH /api/businesses/:id` edit business info
* `GET /api/businesses` return list of businesses- unsure how I will implement search filtering yet(perhaps utilize the query string)
* `GET /api/businesses/:id` view business page, see reviews written about the business, business info, and photos
* `DELETE /api/businesses/:id` delete a business page, including its reviews

Note: CRUD actions for businesses will be BONUS content. 

### `reviews`
* `GET /api/businesses/:id/reviews` show all reviews for a particular business
* `GET /api/users/:id/reviews` show all reviews written by a particular user
* `POST /api/businesses/:id/reviews` write a review, must be tied to a user as well
* `PATCH /api/businesses/:id/review` edit a review
* `DELETE /api/businesses/:id/review` delete a review

Note: these reviews must be tied to both a user and a business through foreign keys. Might not be the best approach to do these nested routes. 

### `reviews` (other option to avoid nested routes)
* `GET /api/reviews` show reviews- must filter somehow by `user_id` or `business_id`
* `GET /api/reviews/:id` show specific review 
* `POST /api/reviews` write a review, must be tied to both a user and a business
* `PATCH /api/reviews/:id` edit a review
* `DELETE /api/reviews/:id` delete a review