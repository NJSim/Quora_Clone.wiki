# Welcome to the Quora_Clone wiki!

Our application, <insert name here>, is a Quora clone application that will include
* Questions
* Answers/comments on answers
* Search Questions
* Topics/Tags
* Bonus: Upvotes, order questions by popularity
* Bonus: Replies to comments
* Bonus: Report/Flag inappropriate content

## [Feature List](https://github.com/NJSim/Quora_Clone/wiki/MVP-Feature-List)
List of features needed for the minimum viable product, MVP

### 1. New account creation, log in, log out, and guest/demo login

* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site. (guest demo login)
* Users can't use certain features without logging in (like fauxtweeting and fauxliking posts).
* Logged in users are directed to their profile page which displays their homepage based on their Likes/Interests.
* Logged out users are directed to a page displaying several recent questions.

### 2. Questions
* Logged in users can post questions.
* Logged in users can edit and delete their own questions.
* All users can view a sampling of the most recent questions posts.

### 3. Answers
* Logged in users can answer questions.
* Logged in users can edit and delete their own answers.

### 4. Search Questions
* Logged in users can search questions by tags.
* Logged in users can search questions by keywords (regex).

### 5. Topics/Tags
* Logged in users can choose tags assigned to their questions
* Logged in users can edit and delete their own tags.
* When posting questions, users are prompted to choose 1 or more tags.

### Bonus 1: Upvotes, order questions by popularity
* Logged in users can upvote or downvote questions.
* Logged in users can upvote or downvote answers.
* All users can order questions by popularity or post date.

### Bonus 2: Replies to comments
* Logged in users can reply to answers using comments.
* Logged in users can edit and delete their own comments.

### Bonus 3: Report/Flag inappropriate content
* Logged in users can report/flag content.


## [User Stories and Acceptance Criteria](https://github.com/NJSim/Quora_Clone/wiki/User-Stories)

### Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the lob-up form. So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

### Question
* As a logged in user, I want to be able to post new questions.
* * When I'm on the _/new-question_ page: I can write and submit a new question and specify tags


### Post Answer to Question

### Delete Question

### Delete Answer

### Search Questions

### Log Out

## Database Schema

## API Documentation

## Frontend Routes