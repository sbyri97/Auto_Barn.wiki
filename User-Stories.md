## Login/Logout

### Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

_**Acceptance Criteria**_

- [ ] There should be a modal pop up that shows the sign up form.
- [ ] The form modal should have a textbox for email, password, confirm password, first name, username, and last name.
- [ ] When the continue button is clicked the modal should close and should be redirected to splash page.

### Login

* As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

_**Acceptance Criteria**_

- [ ] There should be a modal pop up that shows the login form.
- [ ] The form modal should have a textbox for email and password.
- [ ] When the login button is clicked the modal should close and should be redirected to splash page.

### Demo user

* As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up

_**Acceptance Criteria**_

- [ ] A demo user login button is clearly visible on both the /signup and /sign-in pages.


## Sell Your Car (Listings: create, read, update, delete)

* As a signed in user, I want to be able to view, create, edit, and delete a car listing that belongs to the user.

_**Acceptance Criteria**_

- [ ] Logged-in users should see a button called sell on the navbar to click to list their car for sale.
- [ ] The car form will have a place to enter the price, the mileage, the exterior car color, interior car color, body style, fuel type and a place to add images.
- [ ] The users cars that are listed can be seen on the users individual profile page.
- [ ] User can delete a car by clicking on the delete button found on the users individual profile page under their listed cars.
- [ ] User can also edit the car listing by clicking on "edit car details" in their users individual profile page.

## Book a car to try for 5 days (Create, read, edit, delete)

* As a signed in user, I want to be able to try a car that I am about to buy for 5 days.

_**Acceptance Criteria**_

- [ ] A logged in user will be able to see a try now button that is clickable to open the calendar for reserving the car to try.
- [ ] The logged in user will be able to select a start date and an end date (must be 5 days or less) in order to reserve a car.
- [ ] The booking and its details can be see under the bookings tab in the users profile.
- [ ] The booking can be deleted if they no longer wish to try the vehicle.
- [ ] The booking can be edited to change start date and end date if they wish to change the days of rental.
* Note: When editing a booking: a user may not select the same date range or dates within their existing booking. i.e. If the original booking dates are March 28 - March 30th, the new start date and end date must be before March 28th or after March 30th (March 25 - March 27 or March 31 - April 2)

# Future Directions (Below)
## Favorites Button (Create, Read, Delete)

* As a signed in user, I want to be able to add cars that I am interested into a favorites list

_**Acceptance Criteria**_

- [ ] There is a button on every car page that has a favorites icon that can be clicked to automatically add the car to a users favorites list.
- [ ] Logged in Users can click on their favorites list that is found under their profile to see all the cars in the favorites list.
- [ ] Logged in users can then delete a car that they no longer wish to shop for from the list by clicking the delete button.

## Search

### Cars

* As a signed in user, I want to be able to use the search feature to find cars based on make and model.

_**Acceptance Criteria**_

- [ ] Clickable search button that brings up the search bar.
- [ ] The search page should find all cars that I search for.
- [ ] Search should populate data when a user stops typing in the search bar.
