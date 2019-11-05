This is the plan for the development of our product. 
# How will you coordinate your work?

1. Who will coordinate the work?

* Albert Li will coordinate the work. Albert is our project manager and will take the lead to keep us on track. Once Albert is unable to keep us on track, CEO Alex will take the responsibility to coordinate all the work.
2. What will their project management practices be?
* Our project management practice will be an agile methodology. Agile allows us more freedom for our requirements to change when compared to the rigidity of the waterfall methodology. Agile also brings an iterative and incremental approach to our development as we develop to improve implementation over time. Besides, since we have a rapid delivery, Agile allows us to release build frequently and each release is based on the previous functionality. 

3 Will conduct use daily or weekly meetings?

* We will conduct weekly meetings at least twice a week after the lecture. We think face-to-face conversations are the best fit for the management practice we chose to have effective communication. In the event that individuals are unable to meet in person, we will conduct video calls.
4. What will the agendas of meetings be?

* The agenda will be people first talking about what they have accomplished since the last meeting, the problems they have. We will discuss as a whole group to help each find a good solution. 
* Secondly, we will examine the work done during the last week and see whether we are satisfied with the work. 
* The next step will be talking about the plans for the whole team and each individual. We will talk about the minimum requirement for each team member to accomplish until the next meeting. We will also discuss the potential problems and how we can better help each other to address the problems. 

# What tools will you use to communicate?
* We will use Slack for general messages, sharing code, etc. We prefer Slack since all of us already have it and use it regularly and it has easy syntax for sharing code. Alternatives include iMessenger since we already formed a group and it is convenient to use, but it does not offer easy code sharing.  

* We will use Google Hangouts for video calls if necessary. Since we are already meeting twice a week, we might not necessarily need video calls, but if needed, we prefer Google Hangout because we all already have it and it also works well with Slack, our primary communication tool.

# Who will own components in your architecture?

* Brian: HomePageView, CourseSearchView, NewReviewView, ReviewView
* Alex: NavBarView, SignInView, AccountCreationView
* Timur: SearchBarView, UserController, CourseController, IndividualReviewView, CourseInfoView, UserModel, CourseTeacherReviewModel
* Aimee: SubmitButtonView
* Albert: OverallRatingView

* When deciding who will be responsible for each component, we assign work to people so that the components they are responsible for could form a bigger function.  In this case, developers could incrementally develop the function of smaller components that built previously by themselves. For instance, Timur is responsible for all the components related to the model. This means he will build the two databases needed for the website all by himself so that it is clear he will make sure all the functions related to the database are correct. Alex is responsible for the components that have similar functionality and serve the same purpose, which is to authenticate the user's identity. Using this method to assign work, we want to make sure developers are clear about the work that will achieve in the context of the whole project and thus we hope to achieve higher productivity. 

# What is the timeline?
**Milestone**|**Components Included**|**Deadlines**
:-----:|:-----:|:-----:
Produce high fidelity prototype for all pages|N/A|5-Nov
Set up a Database (Firebase)|UserModel, CourseTeacherReviewModel|5-Nov
Implement Sign In/Sign Up pages|NavBarView, Sign In, Sign up, UserController|7-Nov
Implement Homepage |SubmitButtonView, SearchBarView, HomePageView, SubmitButtonView|14-Nov
Implement Search Result Page|InstructorView, CourseSearchView|21-Nov
Implement New review page|NewReviewView, CourseController|28-Nov
Implement Course Review Page|OverallRatingView, ReviewView, CourseInfoView, IndividualReviewView|28-Nov
Final verification|Verify and test the website’s all functionality |4-Dec
Release| All components |5-Dec

* We made this schedule based on workload, development order, and the final deadline set by the course. We divided the work into six stages and each stage contains approximates the same amount of workload. We ordered the timeline based on the development of the website. We first assigned the work that every other stage needs to reply on. For instance, the database and overall UI design. Most of the other components need to rely on these two components to achieve their functions completely. We then assigned the work based on a common user flow of the website. In this case, we assigned the account sign in/up as the next milestone. After that, we implemented the homepage, search page, etc. Even our process of verification happens before each commit and deployment, we still leave last week as the final verification stage based on the course deadline in case of any bugs. 

# How will you verify that you've met your requirements?
* Manual testing: Requirements will be manually tested if they involve a database interaction or if they involve a trivial feature that will be harder to test with an automated test. Given the timeframe of four weeks, our team may not have sufficient time to write such tests and have opted to conduct manual testing instead. 

* Jest testing: Requirements will be automatically tested using Jest for page redirection, error messages, and form validation. Tests that do not require database interaction will be easier to implement and will not take much time to write.

* Verifications will be integrated into our process via Jest tests and manual testing. Individuals are responsible for writing and running Jest tests for their respective components. Jest tests will be run before each commit and before deployment. Developers who are responsible for the components will also be responsible for writing Jest testing if we choose to use Jest testing. We think it would be better for developers to write tests since they are familiar with the source code and requirements of the components. 

* Albert and Aimee will be conducting all manual tests after each deployment. Any failure should be reported to people who are responsible for the components. We choose to assign the work to PM and designer in order to reduce the workload of developers. Since PM and the designer attend the discussion about the requirement, they have the ability to conduct manual testing. Moreover, PM and the designer can test the requirement in an end user’s view to make sure the website not only meets the functionality but also easy to use. 

### Requirement and verification process

### Generic Items:
* Across all pages, if the user clicks on the CourseVisor Logo or CourseVisor text in the top left corner, the user is redirected to the homepage.
> We will use a jest test. The test will pass if the redirection to the homepage is successful after clicking on the CourseVisor logo or test.
* Across all pages, if the user is logged in, “Hi, [username]” is displayed in the top right corner. The button “Log out” is displayed underneath “Hi, [username]”.
> We will use manual testing. We will use a test account to log in and check whether the name displayed on the top right corner is the same as the test account’s name. If they are the same, the test is passed. 
* The user is directed back to the review page after submitting a new review for the respective course and instructor.
> We will use a jest test. The test will pass if the redirection back to the review page after submitting a new review for the respective course and instructor is successful.
* If a user clicks on the “Log Out” button, the system should log the user out.
We will use manual testing. The test will pass if the user sees the “Log In” & “Sign Up” buttons in the top right corner, and when clicking on ‘Submit New Review’ on the homepage, the system should redirect the user to the ‘Log In’ page.
* If a user clicks on the “Log Out” button, the user will be redirected to the homepage.
We will use a jest test. The test will pass if the user is redirected to the homepage after clicking the logout button.
* If a user is not logged into the website, login and sign up buttons are displayed in the top right corner.
We will use a manual test. The test will pass if the login and signup buttons are shown in the top right corner, and when the users log out when signed in, the login and signup button will show up in the top right corner again.
* If a user clicks on the login button, the user will be directed to the login page.
We will use a jest test. The test will pass if the user is redirected to the login page after clicking on the login button.
* If a user clicks on the sign-up button, the user will be redirected to the account creation page.
We will use a jest test. The test will pass if the user is redirected to the account creation page after clicking on the sign up button.
Homepage
* If the user clicks login, the user will be redirected to the login page.
We will use a Jest test. The test will pass if the user is redirected to the login page after clicking login.
* If the user clicks sign up, the user will be redirected to the account creation page.
We will use a Jest test. The test will pass if the user is redirected to the account creation page after clicking sign up.
* If the user clicks submit a review and is logged in, the user will be redirected to the review submission page.
We will manual test. We will use a test account and log that account in. In this case, we will click the “submit new review” on the homepage. The test will be passed is the click direct users to the review submission page. 
* If the user clicks on submit a review and is not logged in, the user will be redirected to the login page.
We will use manual testing. The test will pass if the redirection to the homepage is successful after clicking on “Submit New Review” button, while being logged out.
* If the user clicks on the CourseVisor logo or text, the user will reload the homepage.
We will use a Jest test. The test will pass if the homepage is reloaded after clicking on the CourseVisor logo or test.
* If the user clicks on the magnifying glass without any text in the search bar, an error message will appear that asks the user to provide a class to search.
We will use a Jest test. The test will pass if an error message displays after the user clicks on the magnifying glass without any text in the search bar.
* If the user provides input in the search bar and clicks on the magnifying glass, the user will be redirected to a search result page for the input.
We will use a Jest test. The test will pass if the search result page for the search input is displayed after the magnifying glass is clicked by the user.
### Account Creation
* If the user clicks sign up and an account with the same email already exists, the account will not be created and an error message will be shown that says “Account with this email already exists”.
We will use a manual test. The test will pass if the error message displays when the user clicks sign up using an email that the user previously used for a different account and knows that the respective account already exists in the database.
* If the user clicks sign up and an account with the username or email address already exists, the account will not be created and an error message will be shown that says “Account with this username already exists”.
We will use manual test. We will first create a test account in the database and use the same username to create an account on the account creation page. We will also use the same email address to do so. If the user failed to create an account in both of the two cases, the test is passed. 
* If the user clicks sign up and the input in the “confirm password” field does not match the input in the “password” field, the account will not be created and an error message will be shown that says “Passwords do not match”.
We will use a Jest test. The test will pass if an error message that says “Passwords do not match” shows up after the user inputs mismatching passwords and clicks sign up.
* If the user clicks sign up and the email and username have not been previously used and the inputs in the “password and “confirm password” fields match, the account will be successfully created and the user will be redirected to the login screen.
We will use a manual test. The test will pass if the user is directed to the login screen previously unregistered “password” and “confirm password” are provided by the users
* If the user clicks login, the user will be redirected to the login page.
We will use a Jest test. The test will pass if the user is redirected to the login page after the user clicks login.
Account Log In
If the user clicks login and there is no account with a matching username or email and password, the user will fail to log in and an error message will show that says “Incorrect username, email, or password”.
We will use manual test. We will delete our previous test account from the database so that we know an account that does not exist in the database. We will use the deleted test account’s email address, username, and password to log in. If the log in failed, the test passed. 
* If the user clicks login and there is an existing account with a matching username or email and password, the user will be logged in and redirected to the homepage.
We will use a manual test. We will first create a testing account in the database. We will use the test account’s username, email, and password in the login interface. The test will be passed if we are redirected to the homepage and users can see the test account’s name display on the top right corner. 
Search
* If the user clicks on the magnifying glass without any text in the search bar, an error message will appear that asks the user to provide a class to search.
We will use a Jest test. The test will pass if an error message appears that asks the user to provide a class to search after clicking on the magnifying glass without any text in the search bar.
* If the user provides input in the search bar and clicks on the magnifying glass, the user will be redirected to a search result page for the input.
We will use a Jest test. The test will pass if the user will be redirected to a search result page for the input after the user provides input in the search bar and clicks on the magnifying glass.
* If the user clicks on the magnifying glass with text for a course that is in the database and there are reviews for the course, the search query will remain in the search bar and the course title will be displayed in the middle of the screen. The page will display professors of the course below.
We will use a manual test. The test will pass if the user knows that there are existing reviews for a specific course and instructor and searches for the same course, the 
* If the user clicks on a professor, the user will be redirected to the review page of the course for the professor.
We will use a Jest test. The test will pass if the user is redirected to the review page of the course for the professor after the user clicks on a professor.
* If the user clicks on the magnifying glass with text for a course that is not in the database, the user will be redirected to the no existing review page.
We will use a Manual test. The test will pass if the user is redirected to the results page with text “No Existing Review” in the middle of the page after the user clicks on the magnifying glass, given that there is no such course in the database.
### No existing review page
* If the user clicks on the submit new review button and is not logged in, the user will be redirected to the login page.
We will use a Manual test. We will not logged in and try to click the submit button. The test will be passed if we redirected to the login page after the click. 
* If the user clicks on the submit new review button and is logged in, the user will be redirected to the review submission page.
We will use a manual test. We will log in to the website using a pre-existed test account, and click the submit new review button. If the user directed to the review submission page, the test passed.
Review Page
* If the user is logged in and clicks “submit new review” page on this page, the user will be redirected to the review submission page, with the course instructor and course name fields auto-filled with the course instructor and course name of the previous review page.
We will use manual testing. We will log in to the website with a pre-existed test account and click the button on the review page. The test will pass if the course name and instructor text inputs are auto-filled with the correct course and instructor.
If the user is not logged in and clicks the “submit new review” page on this page, the user will be redirected to the login page.
We will use manual testing. We will not be logging in to the website and click on the button in the review page. The test will pass if we are redirected to the login page.
* If the user hovers the pointer over the question mark next to the title of each numerical rating, a hint will appear to explain the meaning of that specific rating's concept and the interpretation of the numerical rating. When the pointer moves out of the question mark area, the hint will disappear. All numerical ratings are on a Likert scale from 1 through 5.
We will use manual testing. The test will pass if a popover appears under the question marks next to each rating criterion when the cursor hovers over the question mark, and the content matches up to the criteria that are being tested. All three criteria will need to pass the test for us to be fully sure this part is done correctly.
For the workload, the hint will display that a 1 represents the most work and a 5 represents minimal work. For grading, the hint will display that a 1 represents harsh grading and a 5 represents lenient grading. For the instructor, the hint will display that a 1 represents an ineffective instructor and a 5 represents an effective instructor.
We will use manual testing. The test will pass if the content of the popover mentioned in the previous requirement is correct. Namely, the content of the popover hint that should appear while hovering over the workload hint should be about rating the workload, the content of the popover hint that should appear while hovering over the grading hint should be about rating the grading, and the content of the popover hint that should appear while hovering over the instructor hint should be about rating the instructor.
### Review Submission
 * It is required for the user to make select numerical ratings for workload, grading, and instructor. All numerical ratings are on a Likert scale from 1 through 5.
We will use a Jest test. The test will pass if the website does not allow the users to submit a review without completing all the ratings when all other required inputs are correctly filled and the users can successfully select the ratings.
* If the user hovers the pointer over the question mark next to the title of each numerical rating, a hint will appear to explain the meaning of that specific rating's concept and the interpretation of the numerical rating. When the pointer moves out of the question mark area, the hint will disappear. All numerical ratings are on a Likert scale from 1 through 5.
We will use manual testing. The test will pass if a popover appears under the question marks next to each rating criterion when the cursor hovers over the question mark, and the content matches up to the criteria that is being tested. All three criteria will need to pass the test for us to be fully sure this part is done correctly.
For the workload, the hint will display that a 1 represents the most work and a 5 represents minimal work. For grading, the hint will display that a 1 represents harsh grading and a 5 represents lenient grading. For instructors, the hint will display that a 1 represents an ineffective instructor and a 5 represents an effective instructor.
We will use manual testing. The test will pass if the content of the popover mentioned in the previous requirement is correct. Namely, the content of the popover hint that should appear while hovering over the workload hint should be about rating the workload, the content of the popover hint that should appear while hovering over the grading hint should be about rating the grading, and the content of the popover hint that should appear while hovering over the instructor hint should be about rating the instructor.
* If the user does not fill in all required fields which are course, instructor, numerical ratings, and clicks submit new review, the review will not be created and an error message will display saying “please complete required fields”.
We will use a Jest test. The test will pass if an error message displays saying “please complete required fields” if the user does not fill in all required fields which are course, instructor, numerical ratings, and clicks submit new review.
* If the user clicks confirm button, the error message will disappear and the user may continue to edit the review on their previous work.
We will use a Jest test. The test will pass if the error message will disappear and the user may continue to edit the review on their previous work if the user clicks the confirm button.
* If the user makes changes to all required fields which are course, instructor, numerical ratings, and tag selection and clicks submit the new review, the review will be successfully created and the user will be redirected to the review page for the course that the newly submitted review was for.
We will use a Jest test. The test will pass if the review is successfully created and if the user is redirected to the review page for the course that the review was for.
* The text review box is an optional field. Whether it is filled in or not will not affect the submission of a review when a user clicks to submit a new review.
We will use the jest test. The test will pass if a new review is able to be successfully submitted either with or without filling out the text review box as long as all the other inputs that are set as required are correctly filled in.
* If the user clicks Cancel, the user will be redirected to the homepage.
We will use the jest test. The test will pass if the website redirects the users back to the homepage whenever the cancel button is clicked.
* Each little square in the numerical ratings represent 1 point with 5 points totally.
We will a manual test. We will use the test account to submit a new review and mark the numerical ratings we did. After submitting the review, we will look at the review page again to see whether the result fits our record.

