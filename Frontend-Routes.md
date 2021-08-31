## Frontend Component Organization:
* Root 
    * App
        * `NavBar`
            * `NavLinks`
            * `SearchBar`
        * `[Main Component]`

The following routes will be defined inside the `App` component. They will render as the `[Main Component]` above. Search bar will always be present at the top of the screen.

## If not logged in:
* `/`
    * `SplashPage`
        * `AuthHeader`
* `/login`
    * `LoginForm`
* `/signup`
    * `SignUpForm`

## If logged in:
* `/`
    * `SplashPage`

## Either logged in or logged out:
* `/`
    * `SplashPage`
        * `SearchBar`
* `/businesses`
    * `BusinessIndex`
        * `BusinessIndexItem`
    * `Map`
* `/businesses/:businessId`
    * `BusinessDetails`
    * `ReviewsIndex`
        * `ReviewsIndexItem`
* `/businesses/:businessId/reviews/new`
    * `ReviewForm`
* `/users/:userId`
    * `UserDetails`
    * `ReviewsIndex`
        * `ReviewsIndexItem`

I'm still learning how to utilize the url query string for this app's search functionality. I'll need to use the query string parameters to query the database and return results to populate the `BusinessIndex` component. I am also still debating on the inclusion of a user profile page (and its corresponding route). It may be implemented as a bonus feature. To start, I'd like my core functionality to center around businesses and reviews.  

## Modals:

Still unsure if I will use modals. I don't seem to need to, but I think they're cool, so I'd like to.
* Sign In

