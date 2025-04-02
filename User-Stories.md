## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

* When I'm on the /signup page:

* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.

* I would like the website to log me in upon successful completion of the sign-up form.

* So that I can seamlessly access the site's functionality.

* When I enter invalid data on the sign-up form:

* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

* So that I can try again without needing to refill forms I entered valid data into.

## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

* When I'm on the /login page:

* I would like to be able to enter my email and password on a clearly laid out form.

* I would like the website to log me in upon successful completion of the log-in form.

* So that I can seamlessly access the site's functionality.

* When I enter invalid data on the log-in form:

* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

* So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

* When I'm on either the /signup or /login pages:

* I can click on a Demo User button to log me in and allow me access as a normal user.

* So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.

* While on any page of the site:

* I can log out of my account and be redirected to a home or login page.

* So that I can easily log out to keep my information secure.

# Questions

## GET Questions
* As a user that is not logged-in, I should be able to view all questions.

* When I'm on the /questions page I should be able to view all questions.

* Questions should be paginated and I should be able to filter by the oldest and newest questions.

* I should see a button at the top of the page for asking a question ("Ask question").

* I should be able to view all the questions that I posted

## CREATE a Question
* As a logged-in user, I should be able to post a question. 

* If I'm not logged-in when clicking on the "Ask Question" button, then I'm redirected to a login page.

* As a logged-in user, I am redirected to the create question page, which has an input for Title and text area for writing the question.

* The question should be posted after I click on "Post Question"

## UPDATE Question
* As a logged-in user, I should be able to view all the questions that I posted and be able to edit the content of the text when clicking on "Edit" button next to a question.

* I should see a modal for updating a question after clicking "Edit".

* The updated question is successfully posted again after the update button is clicked.

## DELETE Question
* As a logged-in user, I should be able to view all the questions that I posted and be able to delete the question if "Delete" is clicked.

* The "Delete" button should take me to a modal that asks me if I am sure that I want to delete a question.

* When the "delete" button is clicked, the question is removed from the database.

# Answers/Comments

## GET Answers/Comments
* As a user that is not logged in, I should be able to view the answers and comments for a question that has been posted on a new page.

* As a user that is logged-in , I should be able to view all the answers/comments for questions that I posted on a new page.

## CREATE Answers/Comments
* As a logged-in user, I should be able to comment on a question that someone else posted when a "Comment" button is clicked.

* As a logged-in user, I should see a modal for submitting a comment.

* As a user that is not logged-in, I should not be able to click on the "Comment" button

* The comment should appear under the main question when the comment is posted.

## UPDATE Answers/Comments
* As a logged-in user, I should be able to see all the comments that I posted.

* I should be able to edit the comments by clicking on the "Edit" button.

* A modal should appear to edit the comment after clicking "Edit".

* I should not be able to edit a comment if it is not mine.

## DELETE Answers/Comments
* As a logged-in user, I should be able to see all the comments that I posted.

* I should be able to delete the comment by clicking "Delete" button

* A modal should appear asking me if I want to continue with comment deletion.

* I should not be able to delete a comment if it is not mine.

 # Saved Questions

## GET Saved Questions
* As a user that is logged-in, I should be able to view all saved questions.

* Saved questions should be paginated and I should be able view newest saved questions first.

## CREATE a Saved Question
* As a logged-in user, I should be able to add a saved question. 

* If I'm not logged-in when clicking on the "save" button, then I'm redirected to a login page.

* The question should be added to "/saved-questions" after I click on "Post Question"

## DELETE Question
* As a logged-in user, I should be able to delete a saved question if "Delete" is clicked.

* The "Delete" button should take me to a modal that asks me if I am sure that I want to delete a saved question.

# Tags

## GET Question Tags
* As a user that is logged-in, I should be able to view all tags that are associated with a question.

## CREATE a Question Tag 
* As a logged-in user, I should be able to add a tag to a question at the time I create a question. 

* The tag should be added to "/question/:id" (frontend path) after I click on "Add Tag" button

## DELETE Question Tag
* As a logged-in user, I should be able to delete a tag from my question if "x" on a tag is clicked.

* The tags with an "x" should be visible on the User Questions page, which lists all of the current user's questions.
