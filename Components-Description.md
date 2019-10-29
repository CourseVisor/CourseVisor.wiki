
# HomepageView
The HomepageView is a page view that displays the homepage of the website, including the header, search bar, and submit a new review function.  
* It resides on the client. 
* It communicates with the following:
1. It communicates with **SubmitButtonView** to navigate users to the review submission page.
2. It communicates with the **SearchBarView** to enable the search functions.
3. It communicates with **SignInView** and **AccountCreationView** for users to sign in or create a new account. 

# SubmitButtonView
The view represents the “submit new review” button. It will direct users to the review submission page. 
* It resides on the client-side.
* It communicates with the following:
1. It is part of the **HomepageView**, **CourseSearchView**, and **ReviewView**.
2. It communicates with **UserModel** through **UserController** to verify user identity. 
3. It directs users to either **NewReviewView** or **SignInView** according to the user’s identity.

# CourseSearchView
It displays the search results from the SearchBarView.
* It resides on the client-side. 
* It communicates with **CourseTeacherReviewModel** through **CourseController** to search the database for the result. 


# NewReviewView
It displays the content of the review submission page.
* It resides on the client-side. 
* It communicates with the following:
1. It communicates with the **CourseTeacherReviewModel** through **CourseController** to store user’s ratings. 
2. It communicates with the **UserModel** through **UserController** to retrieve the user’s identity.
3. It communicates with **HomepageView** to direct users to the homepage if users click “cancel”.

# NavBarView
The NavBarView is a navigation bar that appears at the top of every page of the website that allows users to easily navigate to the homepage and user authentication (Sign in, sign up, logout).
* The NavBarView resides on the client.
* The NavBarView communicates with the following components:
1. It communicates with the **HomepageView** to direct the user to the homepage.
2. It communicates with the **SignInView** to direct users to the sign-in page. 
3. It communicates with **AccountCreationView** for creating a new account. 

# SearchBarView
The Search bar is an input box with a search button that appears on every page except the submit review page and login/logout page.
* The view resides on the client
* SearchBarView communicates with the following components:
It communicates with **CourseSearchView** through CourseController in order to display search results.


# SignInView
SignInView is a view that displays fields for the user to provide their username or email and password to log in.
* The view resides on the client.
* SignInView communicates with the **UserModel** through **UserController**. The SignInView can ask the UserController to authenticate the user and log the user in.

# AccountCreationView
 This view enables users to create an account with necessary information filled in. 
* The view resides on the client.
* AccountCreationView communicates with the * UserModel through * UserController. The * AccountCreationView can ask the **UserController** to create a new user in the UserModel.

# UserController 
This controller is responsible for all data interactions related to users’ identifying data, including the authentication of the user, create a new account. 
* It resides on the client-side. 
* It communicates with the following components:
1. It communicates with **UserModel** to authenticate users’ identities or create a new account in the database. 
2. It communicates with  **SignInView** and **AccountCreationView** to authenticate user’s sign in or create a new account for users.

# CourseController 
The controller is responsible for all data associated with the course review, including the overall course review, individual user’s review, course name, instructor name, and user identity. 
* It resides on the client-side. 
* It communicates with the following components:
1. It communicates with **CourseTeacherReviewModel** to retrieve or add a new review for a specific combination of course name and instructor name. 
2. It communicates with **OverallRatingView** to display a course overall rating. 
3. It communicates with **CourseSearchView** to display the course name and instructor name in the database.
4. It communicates with **NewReviewView** to add a new review in the database. 
5. It communicates with **IndividualReviewView** to display an individual user’s review for a specific course. 
6. It communicates with **CourseTeacherReviewModel** to add or retrieve data.



# OverallRatingView
This view shows the overall ratings at each course review page, including the numerical ratings for workload, grading, instructor, and the tags for the course review. 
The view resides on the client-side.
It communicates with the following components: 
It communicates with the CourseInfoView to retrieve data about the course name and instructor name. 
It communicates with CourseTeacherReviewModel through CourseController to retrieve data about the overall ratings. 
It is part of the CourseInstructorView to display the whole review page. 

# IndividualReviewView
The ratings are individual ratings in the course review page. It shows the individual user’s review of the course.
The view resides on the client-side.
It communicates with the following components:
It communicates with the UserModel through UserController to retrieve data in order to identify the user’s identity. 
It communicates with CourseTeacherReviewModel through CourseController to retrieve data about the individual user’s ratings.
It is part of the CourseInstructorView to display the whole rating for a course. 

# CourseInstructorView (on Course page)
This view displays the teacher’s name for a specific course.
The view resides on the client-side.
InstructorView communicates with the following components:



# ReviewView
It displays an individual course review for a specific instructor. 
It resides on the client-side. 
It communicates with the following components:
It interacts with  CourseTeacherReviewModel through CourseController to retrieve user’s reviews in the database. 
It interacts with UserModel through UserController to retrieve user’s identifying data. 
It communicates with CourseInfoView to display the course name and instructor name. 
It communicates with NavBarView to display the header. 


# CourseInfoView
This view displays course name (prefix and course number) and instructor name. It appears at each course review page and review submission page if the user triggers autofill function. 
It resides on the client-side.
It communicates with:
 CourseTeacherReviewModel through CourseController to retrieve data and authenticate the course name.
 CourseSearchView to retrieve information about course name and instructor name


# UserModel - Timur
The UserModel is a model that stores all of the user information. The structure of this model will be as following:
The model resides on the server.
It communicates with UserController to exchange information related to users’ identity, including username, email, and password. 

# CourseTeacherReviewModel - Timur
The CourseTeacherReviewModel is a model that stores all of the reviews for each course-teacher combination. The structure of this model will be as following:

The model resides on the server-side.
It communicates with CourseController to exchange data associated with reviews for a course-instructor combination, including an individual review from a specific user or the overall review for a single combination. 
