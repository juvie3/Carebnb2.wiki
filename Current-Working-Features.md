
## Feature: Landing Page - List of All Spots

For site visitors or authenticated users, a landing page is provided with a list of spots offered for rent with a thumbnail image, location, price, and star rating.

## Feature: View Spot Details

For site visitors or authenticated users, they will see a minimum of 1 image (preview image) on the spot's details page with:
- The location, with the country
- 1-5 spot images
- The host's name
- A description
- The price

## Feature: View Rating and Reviews

For site visitors or authenticated users, when viewing the home page, they will see the rating of each spot (average rounded to 1 decimal place).

Also, for site visitors or authenticated users, when viewing a spot's details, they will see the reviews posted for that spot. Starting with the most recent.

For an authenticated user, if there are no reviews yet, they should see a prompt encouraging them to leave the first review.

For site visitors or authenticated users, they will see the average rating for the spot rounded to the nearest single decimal place, followed by the number of reviews posted for that spot.

## Feature: Create a New Spot

- As an authenticated user, you can create a spot to include in the listings.
- As an authenticated user, if you make a mistake while creating a spot, you will get useful error messages (a.k.a. validation).
- As an authenticated user, when you successfully create a spot, you will see its details immediately.

## Feature: Post a Review

- As an authenticated user, when viewing a spot's details, you can leave a review about that spot.
- As an authenticated user, when posting a review, you can set a star rating from 1 to 5.
- As an authenticated user, when posting a review, if you forgot to enter text or a rating for the message, the submit button will be disabled until text is entered and a star rating is given.

## Feature: Manage Spots

- As an authenticated user, you will be able to view the spots you have posted in one place.
- As an authenticated user, you will be able to update a spot you posted.
- As an authenticated user, you will be able to delete a spot you posted.
- As an authenticated user, if you have not posted any spots, you will see a friendly prompt to create your first one.

## Feature: Update a Spot

- As an authenticated user, you will be able to update a spot you created. Currently, you can not update images, but that feature will come soon.

## Feature: Delete a Spot

- As an authenticated user, you can delete a spot you created.
- As an authenticated user, you will be prompted to confirm deleting a spot before it happens.

## Feature: Delete a Review

- As an authenticated user, you will be able to delete a review you posted.