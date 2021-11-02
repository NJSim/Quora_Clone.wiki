# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/users/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/users/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form. So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/users/signup` or `/users/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying login page.
      * So that I can easily log out to keep my information secure.

## Spots
### View Spots
* As a logged in user, I want to be able to.....
### Create Spots
### Update Spots
### Delete Spots

## Bookings
### View Bookings
### Create Bookings
### Update Bookings
### Delete Bookings

## Reviews
### View Reviews
### Create Reviews
### Update Bookings
### Delete Reviews



## Questions

### Create Questions
* As a logged in user, I want to be able to post new questions.
  * While on any page of the site: 
    * I can find the "Add question" button on the top right end of the navigation bar.
    * I can click on the "Add question" button and it will take me to the `/new-question` page, where a modal will show up with a field to enter my question.
    * BONUS: While entering my question, a dropdown will show below the questions field to suggest similar questions.

### Update Questions
* As a logged in user, I want to be able to edit my posted questions.
  * When I'm on the '/' page, I can update my posted questions through the 'my questions' button.

### Delete Questions
* As a logged in user, I want to be able to delete my questions.
  * When I'm on the `/` page, I can delete questions through the 'my questions' button.

### View All Questions
* As a logged in user, I want to be able to view all my questions.
  * When I'm on the '/' page: 
    * I can view all of the questions I have asked through the 'my questions' button

## Answers

### Create Answers
* As a logged in user, I want to be able to post new answer.
  * When I'm on the `/questions/:questionId` page: 
    * I can write and submit a new answer to the specified question.

### Update Answers
* As a logged in user, I want to be able to update my answers,
  * When I'm on the '/' page, I can update my posted answers through the 'my answers' button.

### Delete Answers
* As a logged in user, I want to be able to delete my answers.
  * When I'm on the `/` page:
    * I can delete answers through the 'my answers' button.

### View all Answers
* As a logged in user, I want to be able to view all my answers.
  * When I'm on the '/' page: 
    * I can view all of the answers I have posted through the 'my answers' button

## Search

### Search Questions
* As an unregistered and unauthorized user, I want to be able to search questions.
  * While on any page of the site:
    * I can find a search box on the navigation bar to enter my question, and the search bar will be able to provide me a list of suggested questions.
      * So I can easily find the relevant questions.