# User-facing routes

## `/login`
### Log in page
This page display a log in form
* `GET/login`
* `POST/login`

## `/signup`
### Sign up page
This page displays a sign up form
* `GET/signup`
* `POST/signup`

## `/`
### Home page
This page displays the most recent questions and answers
 - unauthorized user have/can:
   - navigation bar: login/signup button, search bar
 - logged in user have/can:
   - navigation bar: add question and logout buttons, search bar
   - upvote the questions on this page. 
   - menu on the left includes: My questions, My answers buttons.
* `GET/signup`
* `POST/signup`

## `/my-questions`
### My questions page
This page displays the most recent questions posted by the logged in user, as well as a navigation bar with add question and logout buttons for logged in user. Logged in user have menu on the left includes: My questions, My answers buttons.
* `GET/signup`
* `POST/signup`



##  `/my-answers`
### My questions page

##  `/questions/:questionId`
### Individual question page

## `/`
### Delete question page

## `/`
### Edit question page

## `/`
### Delete answer page

## `/`
### Edit answer page