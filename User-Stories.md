# Sign up:
   - As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   - When I'm on the /signup page, I would like to enter my email, username, first name, last name, and preferred password on 
   a clearly laid out form.
   - I expect the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the 
   site's functionality.
   - If I enter invalid data on the sign-up form, I want the website to inform me of the validations I failed to pass and 
   prevent me from submitting until all fields pass validation. This way, I can fix the invalid fields and attempt to submit 
   again.

# Log in:
   - As a registered and authorized user, I want to be able to log in to the website via a log-in form.
   - When I'm on the /login page, I expect to see a clearly laid out form where I can enter my email and password.
   - Upon successful completion of the log-in form, I want the website to log me in so that I can seamlessly access the site's 
   functionality.
   - If I enter invalid data on the log-in form, I expect the website to inform me of the validations I failed to pass and 
   prevent me from submitting until all fields pass validation. This allows me to fix the invalid fields and attempt to submit 
   again.

# Demo User:
   - As an unregistered and unauthorized user, I would like an easy-to-find and clearly labeled button on the /login pages that 
   allows me to visit the site as a guest without signing up or logging in.
   - When I'm on the /login page, I can click on a Demo User button to log me in and grant me access as a 
   normal user.
   - This feature allows me to test the site's features and functionality without needing to stop and enter credentials.

# Log Out:
   - As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.
   - While on any page of the site, I expect to see a log out button in the navigation bar.
   - Clicking on the log out button should log me out of my account and redirect me to the homepage.
   - This feature makes it easy for me to log out and keep my information secure.

# Sign up and Log in buttons:
   - As an unauthenticated user, I want to see sign up and log in buttons on the website.
   - If I am not logged in, I expect to see clearly labeled sign up and log in buttons on relevant pages, such as the homepage 
   or navigation bar.
   - Clicking on the sign up button should load a sign up modal with a sign up form.
   - Clicking on the log in button should load a log in modal with a log in form and Demo User button.
   These buttons provide a convenient way for unauthenticated users to access the sign-up and log-in functionality.

# List of All Spots
- As a site visitor or authenticated user, I want to see a list of spots offered for rent with a thumbnail image, location, and price at the root directory "/".
- As a user, I should see a grid layout with no more than four spots per row and no less than 1 per row.
- As a user, I want each spot tile to have a tooltip displaying the name of the spot.
- As a user, I want each spot tile to have a star rating indicating its average rating.
- As a user, I want to be able to click on a spot tile to navigate to its detail page.


# View Spot Details
- As a site visitor or authenticated user, I want to see a minimum of 1 image (preview image) on the spot's details page, along with the location, host's name, description, and price.
- As a user, I want to be able to view additional spot images on the details page.
- As a user, when see the reviews I should see the reviewer's first name, date of the review, and the comment. 
- As a user, I want to be able to see the average rating, the number of reviews, and all reviews beneath the spot details.
- If a spot is brand new or has no ratings, there will be no reviews and the rating will be "New"
- If I am the owner of the spot, I will not be able to post a review or reserve the spot.
- As a user, I want to see a "Reserve" button on the details page to initiate the booking process.

# Create a New Spot
* When on `/spots/new`
  * As an authenticated user, I want to be able to create a new spot to include in the listings via a create a new spot form.
  * When I am on the form I would like to enter the country, address, city, state, and optional inputs for latitude and longitude.
  * also on the form, I want to be able to add a description, a title, the price, and a input to enter image URLs.
  * If I enter invalid data on the sign-up form, I want the website to inform me of the validations I failed to pass and 
   prevent me from submitting until all fields pass validation. This way, I can fix the invalid fields and attempt to submit 
   again.
  * At the bottom of the form will be a Create Spot button. Upon successful completion, I will be directed to `/my-spots` where I can view and manage my spots.

# Manage Spots
- As an authenticated user, I want to be able to view the spots I have created in one place at `/my-spots`.
  - Each Spot should be it's own card that contains a preview image, the location, the ratings, and a button to update the spot and a button to delete the spot.
    - The update button will direct me to `/spots/:spotId/edit`
    - There will be the same form I saw when creating a new spot. The optional inputs will be Latitude, Longitude, and any Image URLs.
    - The delete button will bring up a modal that will ask me if I am sure I want to delete the spot.
- As an authenticated user, if I have not posted any spots, I want to see a friendly message.

# Update A Spot
- As an authenticated user, I want to be able to update a spot I created.
- As an authenticated user, I want the spot update form to be pre-populated with the existing spot information.
- As an authenticated user, I want the updated spot details to be displayed after a successful update.

# Delete A Spot
- As an authenticated user, I want to be able to delete a spot I created.
- As an authenticated user, I want to be prompted to confirm the deletion of a spot before it is permanently removed.
- As an authenticated user, I want the spot to be removed from the spot list immediately after deletion.

These user stories address key functionalities related to signing up, logging in, using a demo user, and logging out in the CozyNest application. They aim to provide a seamless and user-friendly experience for both registered and unregistered users.