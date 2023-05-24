# User Stories
"who," "what," and "why"

## Users
template credits to: [example project planning docs / user_stories.md](https://github.com/appacademy/Module-6-Resources/blob/main/group_project_resources/example_project_planning_docs/user_stories.md)
### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Listings

### Create Listings

* As a logged in user, I want to be able to post new Listings.
  * When I'm on `/listings/new` page: 
    * I fill out a form and submit a new Listing
      * So that I can advertise my listing and bring in more customers. 

### Read Listings

* As a logged in or logged out user, I want to be able to view Listings. 

  * When I'm on the `/listings` page: 
    * I can view all the listings.
      * So that I can browse and see if any listings interest me. 

* As a logged in or logged out user, I want to be able to view a specific Listing and it's associated Reviews. 

  * When I'm on the `/listings/:id` page:
    * I can view the content of the Listing, as well as the associated Reviews. 
      * So that I can read and interact with the reviews of other people, and add my own review in the Review section. 

### Update Listings

* As a logged in user, I want to be able to edit my Listings by clicking an Edit button associated with the Listings anywhere that the Listing appears. 
  * When I'm on the `/listings, /listings/:id`, or `/users/:id/listings pages`:
    * I can click 'Edit' to make permanent changes to Listings I have posted.
      * So that I can fix any errors or make changes in my Listings. 

### Delete Listings

* As a logged in user, I want to be able to delete my Listings by clicking a Delete button associated with the Listing anywhere that the Listing appears. 
  * When I'm on the `/listings`, `/listings/:id`, or `/user-profile/:userId/listings` pages:
    * I can click 'Delete' to permanently delete a Listing I have posted.
      * So that if my restaurant goes out of business, I can easily remove it. 

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new Reviews.
  * When I'm on the `/reviews/new` page:
    * I can write and submit a new Review.
      * So that I can rate it out of 5 stars and share what I liked and didn't like about it. 

### Read Reviews

* As a logged in or logged out user, I want to be able to read reviews on listings. 

  * When I'm on the `/listings/:id` page:
    * I can view the Reviews posted for that Listing. 
      * So that I can read what people think about the business/restaurant. 

### Update Reviews

* As a logged in user, I want to be able to edit my Review by clicking an Edit button associated with the Review. 
  * When I'm on the `/user-profile/:userId/reviews` page: 
    * I can click 'Edit' to make a permanent change to Reviews I have posted.
      * So that I can fix any errors or make changes in my Reviews.

### Delete Reviews

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Review.
  * When I'm on the `/user-profile/:userId/reviews` page:
    * I can click 'Delete' to permanently delete a Review I have posted.
      * So that if my opinion about a business is different, I can easily change it.
