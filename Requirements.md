## Generic Items:

```complete```
Across all pages, if the user clicks on the CourseVisor Logo or CourseVisor text in the top left corner, the user is redirected to the homepage.


```complete``` Across all pages, if the user is logged in, “Hi, [username]” is displayed in the top right corner. The button “Log out” is displayed underneath “Hi, [username]”.

```complete```
The user is directed back to the review page after submitting a new review for the respective course and instructor.

```complete``` 
If a user clicks on the “Log Out” button, the system should log the user out.

* If a user clicks on the “Log Out” button, the user will be redirected to the homepage.

```complete``` 
If a user is not logged into the website, login and sign up buttons are displayed in the top right corner.

```complete``` If a user clicks on the login button, the user will be directed to the login page.

```complete``` If a user clicks on the sign-up button, the user will be redirected to the account creation page.

## Homepage
```complete```If the user clicks submit a review and is logged in, the user will be redirected to the review submission page.

```complete```If the user clicks on submit a review and is not logged in, the user will be redirected to the login page.

```complete```If the user clicks on the CourseVisor logo or text, the user will reload the homepage.

* If the user clicks on the magnifying glass without any text in the search bar, an error message will appear that asks the user to provide a class to search.

```complete```If the user provides input in the search bar and clicks on the magnifying glass, the user will be redirected to a search result page for the input.

## Account Creation
```complete```If the user clicks sign up and an account with the same email already exists, the account will not be created and an error message will be shown that says “Account with this email already exists”.

```complete```If the user clicks sign up and the input in the “confirm password” field does not match the input in the “password” field, the account will not be created and an error message will be shown that says “Passwords do not match”.

```complete```If the user clicks sign up and the email and username have not been previously used and the inputs in the “password and “confirm password” fields match, the account will be successfully created and the user will be redirected to the homepage.


Account Log In
```complete```If the user clicks login and there is no account with a matching username or email and password, the user will fail to log in and an error message will show that says “Incorrect username, email, or password”.

```complete```If the user clicks login and there is an existing account with a matching username or email and password, the user will be logged in and redirected to the homepage.

Search
```complete```If the user clicks on the magnifying glass without any text in the search bar, an error message will appear that asks the user to provide a class to search.

```complete```If the user provides input in the search bar and clicks on the magnifying glass, the user will be redirected to a search result page for the input.

* If the user clicks on the magnifying glass with text for a course that is in the database and there are reviews for the course, the search query will remain in the search bar and the course title will be displayed in the middle of the screen. The page will display professors of the course below.

```complete```If the user clicks on a professor, the user will be redirected to the review page of the course for the professor.

```complete```If the user clicks on the magnifying glass with text for a course that is not in the database, the user will be redirected to the no existing review page.

## No existing review page
```complete```If the user clicks on the submit new review button and is logged in, the user will be redirected to the review submission page.

```complete```If the user is logged in and clicks “submit new review” page on this page, the user will be redirected to the review submission page, with the course instructor and course name fields auto-filled with the course instructor and course name of the previous review page.

* If the user is not logged in and clicks the “submit new review” page on this page, the user will be redirected to the login page.
> We will use manual testing. We will not be logging in to the website and click on the button in the review page. The test will pass if we are redirected to the login page.
* If the user hovers the pointer over the question mark next to the title of each numerical rating, a hint will appear to explain the meaning of that specific rating's concept and the interpretation of the numerical rating. When the pointer moves out of the question mark area, the hint will disappear. All numerical ratings are on a Likert scale from 1 through 5.
> We will use manual testing. The test will pass if a popover appears under the question marks next to each rating criterion when the cursor hovers over the question mark, and the content matches up to the criteria that are being tested. All three criteria will need to pass the test for us to be fully sure this part is done correctly.
* For the workload, the hint will display that a 1 represents the most work and a 5 represents minimal work. For grading, the hint will display that a 1 represents harsh grading and a 5 represents lenient grading. For the instructor, the hint will display that a 1 represents an ineffective instructor and a 5 represents an effective instructor.
> We will use manual testing. The test will pass if the content of the popover mentioned in the previous requirement is correct. Namely, the content of the popover hint that should appear while hovering over the workload hint should be about rating the workload, the content of the popover hint that should appear while hovering over the grading hint should be about rating the grading, and the content of the popover hint that should appear while hovering over the instructor hint should be about rating the instructor.
## Review Submission
* It is required for the user to make select numerical ratings for workload, grading, and instructor. All numerical ratings are on a Likert scale from 1 through 5.
> We will use a Jest test. The test will pass if the website does not allow the users to submit a review without completing all the ratings when all other required inputs are correctly filled and the users can successfully select the ratings.
* If the user hovers the pointer over the question mark next to the title of each numerical rating, a hint will appear to explain the meaning of that specific rating's concept and the interpretation of the numerical rating. When the pointer moves out of the question mark area, the hint will disappear. All numerical ratings are on a Likert scale from 1 through 5.
> We will use manual testing. The test will pass if a popover appears under the question marks next to each rating criterion when the cursor hovers over the question mark, and the content matches up to the criteria that are being tested. All three criteria will need to pass the test for us to be fully sure this part is done correctly.
* If the user does not fill in all required fields which are course, instructor, numerical ratings, and clicks submit a new review, the review will not be created and an error message will display saying “please complete required fields”.
> We will use a Jest test. The test will pass if an error message displays saying “please complete required fields” if the user does not fill in all required fields which are course, instructor, numerical ratings, and clicks submit a new review.
* If the user clicks confirm button, the error message will disappear and the user may continue to edit the review on their previous work.
> We will use a Jest test. The test will pass if the error message will disappear and the user may continue to edit the review on their previous work if the user clicks the confirm button.
* If the user makes changes to all required fields which are course, instructor, and numerical ratings and clicks submit the new review, the review will be successfully created and the user will be redirected to the review page for the course that the newly submitted review was for.
> We will use a Jest test. The test will pass if the review is successfully created and if the user is redirected to the review page for the course that the review was for.
* The text review box is an optional field. Whether it is filled in or not will not affect the submission of a review when a user clicks to submit a new review.
> We will use the jest test. The test will pass if a new review is able to be successfully submitted either with or without filling out the text review box as long as all the other inputs that are set as required are correctly filled in.
* If the user clicks Cancel, the user will be redirected to the homepage.
> We will use the jest test. The test will pass if the website redirects the users back to the homepage whenever the cancel button is clicked.
* Each little square in the numerical ratings represents 1 point with 5 points totally.
> We will a manual test. We will use the test account to submit a new review and mark the numerical ratings we did. After submitting the review, we will look at the review page again to see whether the result fits our record.

```complete```If the user is logged in and clicks “submit new review” page on any course review page, the user will be redirected to the review submission page, with the course instructor and course name fields auto-filled with the course instructor and course name of the previous review page.