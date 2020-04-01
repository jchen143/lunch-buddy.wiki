## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/ (real site redirects to /covid19`
   + `covid19 ad or request sign up/send email component`  
+ `/login`
   + `SessionForm`
+ `/signup`
   + `Signup Form`
+ `/lunch`
   + `Reservation form modal`
   + `LunchIndex`
      + `LunchIndexItem`
+ `/my-account/lunch
   + `ProfileComponent` (Has a Link to Cancel Plan Component) 
+ `/my-account/lunch/cancel
   + `CancelPlanComponent`
+ `/history`
   + `ReservationIndex`
+ `/favorites`
   + `FavoriteIndex`
      + `LunchIndexItem`


