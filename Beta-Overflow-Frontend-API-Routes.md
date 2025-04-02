# Beta Overflow Frontend API Routes
***

This documentation details the user-facing routes for the Splitwise project, reflecting the provided wireframes and features implemented in the frontend React application.

## Landing Page
  * Routes:
    * GET "/": Display the landing page

## Authentication
***

### Log-in
  * Routes: 
     * GET "/login": Display the login form.
     * POST "/login": Authenticates a user and redirects to home page.

### Signup
  * Routes:
     * GET "/signup": Display the signup form.
     * POST "/signup": Authenticates a user and redirects to home page.

### Logout
  * Routes:
    * POST "/logout": Logs a user out.

***

## Questions
   * Routes:
     * GET "/questions": Displays all the questions in a paginated format
     * GET "/questions/:id": Displays a specific question and associated comments.
     * GET "/questions/new": Displays a form for creating a question.
     * POST "/questions/new" Creates a new question and redirects to "/questions".
     * PUT "/questions/:id": Updates a question.
     * DELETE "/questions/:id": Deletes a question and redirects to "/questions"
     * GET "/tags/:id": Gets all tags for a question

***

## Comments
   * Routes:
     * GET "/comments": Displays all the current users comments in a paginated format
     * GET "/comments/:id": Displays a specific comment for associated question.
     * GET "/comments/new": Displays a form for creating a comment.
     * POST "/comments/new" Creates a new comment and redirects to "/questions".
     * PUT "/comments/:id": Updates a comment.
     * DELETE "/comments/:id": Deletes a comment and redirects to "/questions"

***

## Saved Questions
   * Routes:
     * GET "/saved-questions" Displays the current user's saved questions in a paginated format
     * POST "/saved-questions/:id" Creates a saved question for current user
     * DELETE "/saved-questions/:id" Deletes a saved question for current user

***

## Tags
   * Routes:
       * POST "/tags/:id" Creates a tag for a question at the time a question is created
       * DELETE "/tags/:id" Removes a tag from a question.