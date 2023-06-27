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
  - Each spot should be presented as a card, featuring a preview image, location, ratings, and buttons to update or delete the spot.

- ## Update a Spot
  - As an authenticated user, I want the ability to update a spot I created.
  - As an authenticated user, I expect the spot update form to be pre-populated with the existing spot information.
  - As an authenticated user, after clicking the "Update" button on a spot, I should be redirected to the spot's update page at `/spots/:spotId/edit`.
  - As an authenticated user, I want the updated spot details to be displayed after a successful update.

- ## Delete a Spot
  - As an authenticated user, I want to be able to delete a spot I created.
  - As an authenticated user, I want a confirmation modal to appear, asking me to confirm the deletion before permanently removing the spot.
  - As an authenticated user, I expect the spot to be immediately removed from the spot list after confirming the deletion in the modal.

# View Rating and Reviews

## User Stories

As a site visitor or authenticated user:
- When viewing the home page, I want to see the average rating (rounded to 1 decimal place) of each spot.
- When viewing a spot's details, I want to see the reviews posted for that spot in descending order (from most recent).
- If there are no reviews yet, I should see a prompt encouraging me to leave the first review.
- I want to see the average rating (rounded to the nearest single decimal place) and the number of reviews for each spot.

### Home Page

- Each spot tile in the tile list on the home page must display the average star rating immediately below the thumbnail and to the right of the spot's name.
- The average star rating should be represented by a star icon followed by the average rating (e.g., 3.0 or 4.89, NOT 3 or 5).

### Spot Detail Page

- The review summary info should be displayed in two different places:
  - In the callout information box.
  - Before the list of reviews.
- The review summary info should include the average star rating of all the reviews for that spot and the review count.
- The average star rating should be represented by a star icon followed by the average rating (e.g., 3.0 or 4.89, NOT 3 or 5).
- If there are no reviews for the spot, the text "New" should be displayed next to the star icon instead.
- The review count should be an integer representing the total number of reviews for that spot, followed by the text "Reviews" (e.g., "4 Reviews").
- If the review count is 1, it should show "1 Review" (not "1 Reviews").
- There should be a centered dot (·) between the star rating and the review count.
- If the review count is zero (no reviews yet), it should not display the centered dot or the review count (only the average star rating).

### Review List

- The spot's detail page should show a list of reviews below the spot's information.
- The reviews should be listed in descending order, with the newest reviews at the top and the oldest reviews at the bottom.
- Each review in the list should include:
  - The reviewer's first name.
  - The month and year the review was posted (e.g., December 2022).
  - The review comment text.
- If no reviews have been posted yet and the current user is logged in (and not the owner of the spot), the reviews list should be replaced with the text "Be the first to post a review!"

# Post a Review

## User Stories

As an authenticated user:
- When viewing a spot's details, I want to be able to leave a review for that spot.
- When posting a review, I want to be able to set a star rating from 1 to 5.
- If I forget to enter text or a rating for the review, I want to see a friendly error.
### Spot Detail Page

- If the current user is logged in and viewing a spot's detail page for a spot they haven't reviewed yet, a "Post Your Review" button should be displayed between the rating/reviews heading and the list of reviews.
- If the current user is logged in and viewing a spot's detail page for a spot they are the owner of, the "Post Your Review" button should be hidden.
- If the current user is logged in and viewing a spot's detail page for a spot they have already reviewed, the "Post Your Review" button should be hidden.
- If the current user is not logged in and viewing a spot's detail page, the "Post Your Review" button should be hidden.

### Post Review Modal

- Clicking the "Post Your Review" button should open a modal popup window containing a new review form.
- The modal should have a title at the top with the text "How was your stay?".
- It should include a comment text area with a placeholder of "Leave your review here...".
- A star rating input ranging from 1 to 5 stars should be provided, followed by a label of "Stars".
- The submit button should have the text "Submit Your Review".
- The "Submit Your Review" button should be disabled when there are fewer than 10 characters in the comment text area or when no stars are selected.
- In case of a server error, an error message should be displayed below the title (although server errors should not occur under normal circumstances).

### Successful Review Submission

- When a review is successfully created, it should appear at the top of the reviews list.
- The average star rating and review summary info should be updated in both places.

### Delete a Review

#### User Stories

As an authenticated user, I want to be able to delete a review I posted.

#### Review Management

- On a review that the logged-in user has posted, a "Delete" button should be displayed below the review's comment.
- On a review that the logged-in user did not post, the "Delete" button should be hidden.

#### Confirmation Modal

- Clicking the "Delete" button on a review should open a confirmation modal popup window.
- The modal should contain:
  - Title: "Confirm Delete"
  - Message: "Are you sure you want to delete this review?"
  - Red button: "Yes (Delete Review)"
  - Dark grey button: "No (Keep Review)"

#### Deleting a Review

- Clicking the "Yes (Delete Review)" button in the confirmation modal should delete the review.
- After a review is deleted, it should be removed from the review list on the review management page and the spot's detail page.
- No refresh should be necessary.


These user stories address key functionalities related to signing up, logging in, using a demo user, and logging out in the CozyNest application. They aim to provide a seamless and user-friendly experience for both registered and unregistered users.