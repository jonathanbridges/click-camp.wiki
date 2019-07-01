## Frontend Routes

Components are organized as follows:
+ `Root`
    + `App`
        + `Navbar`
        + (main component)
        + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
+ `/`
    + `Splash`
+ `/login`
    + `SessionForm`
+ `/signup`
    + `SessionForm`
+ `/discover`
    + `Search`
+ `/discover/:query` - Query Parameters include `type` and `location`
    + `Listings`
+ `/discover/:listingId`
    + `Listing`