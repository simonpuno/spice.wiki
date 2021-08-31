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

