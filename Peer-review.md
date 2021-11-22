# Project to review: Port Booker

## Installation test

## Code review

## Acceptance test
Acceptance tests are based on 3rd iteration [release notes](https://bitbucket.org/portbooker/portbooker/wiki/Release%20notes).

### Overall
* Intuitive to use.
  #### Bugs and improvements
  * Not all errors are informative for a user. For example, if I try to log in with an email that does not exist, the error is “Firebase: There is no user record corresponding to this identifier. The user may have been deleted. (auth/user-not-found).”
  * Appearance of errors is not consistent.

### Log in and log out
* Users can log in with registered credentials.
* Logging in and logging out is intuitive.
* Cool design with moving waves.
  #### Bugs and improvements
  * It is hard to understand, on which page I am, for boat owners or for port captains, because they look almost identical.
  * Cannot go back to boat owners log in page from port captains log in page.
  * Next time it would be perfect, if there are some test accounts created.
  * Text “Forgot your password” should also have underline, like others links at the page.

### Registration
* Fields are with labels.
* After filling the fields for boat owner registration, the registration is successful and the user can log in.
  #### Bugs and improvements
  * Required fields should be distinguishable from non-required fields.
  * When submitting the form with multiple incorrect values, the error should mention all incorrect values. Currently, the error shown is about one incorrect value.
  * Missing “Confirm password” or option to see the written password.
  * Phone number field allows non-numeric characters. Could insert ‘’boat’’ as phone number.
  * Cannot create an account for port captain. Error: "Function DocumentReference.set() called with invalid data. Unsupported field value: undefined (found in field alt in document portApplications/Port)"

### Side Menu
* Menu options are clickable and redirect to corresponding pages.
  #### Bugs and improvements
  * Sometimes the page selector stays on the previous page item. (Known bug)

### Booking
* Booking is intuitive.
* All necessary information is given for a booking: where to dock, suitable ship sizes and price.

  #### Bugs and improvements
  * Could be a scrollbar in places list, so it is obvious that you can scroll inside the box.
  * There are default dates shown. When using default dates, sometimes error to choose dates is shown.
  * It might be better if after booking the app returns to “My bookings” with a confirmation message there.
  * Dock can be booked for one date several times. (Known bug)

### "Browse ports" page
* Good sections.
* Clicking on a port opens a window with information about it. Can book directly from there.
  #### Bugs and improvements
  * It would be good to have an “All ports” section.

### "My bookings" page
* There is an edit button.
* There is necessary booking information: port, stay dates, and spot.
* Information about bookings stays even after logging out.
  #### Bugs and improvements
  * Cannot understand what “People” stands for.
  * Dates are together and it's hard  to understand where one date starts and another ends. Also users may be confused by date format.
  * Possibility to see information about the port by opening booking would be a good improvement.

### Port captain account
* Could not be reviewed and tested, because it was not possible to create an account for port captain.
Therefore, use cases nine, ten and eleven (Log in for captain, log out for captain and view incoming bookings for captain) have not been reviewed and tested.

### Design
* Good minimalistic design. Beautiful logo.
  #### Bugs and improvements
  * Website is not responsive. Application is hard to use on mobiles/in a small window.









