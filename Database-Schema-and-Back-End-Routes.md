# Database Schema and Back End Routes
## Database Schema
![Untitled(4)](https://github.com/Kariyona/foodiecore/assets/71358850/a0548c9f-a8e6-4470-a4a4-9245d8e4b922)

## Back End Routes
### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for a specific user based on their ID

`GET /api/users/:id/listings`
* Returns all the listings of a user 

### Sessions
`GET /api/auth`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Profile
`GET /api/profile/username`
* Returns the information for the logged in user

### Listings
`GET /api/listings/`
* Returns the information for all Listings

`POST /api/listings/new`
* Creates a new Listing

`GET /api/listings/:id`
* Returns the information for a specific listing based on its ID

`PUT /api/listings/:id/edit`
* Edits the information for listing specified by its ID

`DELETE /api/listings/:id`
* Deletes a specific listing based on its ID

`POST /api/listings/:id/reviews/new`
* Creates a new Review for a specific Listing

`GET listings/:id/reviews`
* Get all Reviews by a Listing's id

### Reviews
`GET /api/reviews/`
* Returns the information for all Reviews

`GET /api/reviews/:id`
* Returns the information for a specific Review based on its ID

`PUT /api/reviews/:id` 
* Edits the information for one Review

`DELETE /api/reviews/:id`
* Deletes a Review based on its ID.



