# Problem Statement

Registration is a stressful time for college students. Students are tasked with registering for classes via university portals that lack detailed course descriptions. Students receive preliminary information about course objectives but obtain little knowledge of course structure and content in a student-centered way. Students have to rely on word of mouth through personal relationships to gather useful information, which is often ineffective given the variation of a course depending on its instructor. Current course evaluation resources such as RateMyProfessor and Uloop are centered around instructor performance such as ratings and evaluations but not the course content that students are interested in. 

# Design Solution

Our solution envisions a website that enables students to read and submit reviews of university courses for a particular instructor. 

## Homepage


![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/homepage.png)

This is the homepage of our website. On this page, users can achieve three different tasks. Firstly, they can use the search bar to search for a particular course with the prefix and course number. Users can also choose to log in or sign up from the navigation bar, redirecting users to the login page or sign up page, respectively. Lastly, they can choose to submit a new review for a course. This will redirect users to the sign in page if users are not signed in. If the user is already signed in, clicking "submit new review" will redirect users to the review submission page.

## Sign up page

![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/signup.png)

A standard sign up page. Users are required to enter the information needed to create an account. If they already have an account, users can click “log in” and the website will direct to the login page. After clicking "sign up", users will be redirected to the login page to login with their newly created account.

## Log in page
![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/login.png)

A standard login page. This page will be shown when users click “log in” anywhere on our website. Users will be required to enter username/email and password in order to log in to their accounts. They can also click to “keep me logged in” so that the browser will keep users logged in unless users explicitly log out.

## Search result page

![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/searchresult.png)

This is the search result page. After users search for a course, the website shows a list of instructors who are currently teaching the course or have previously taught the courses. Users can then choose an instructor to see the view reviews for the respective course and instructor. This will take users to the course review page. Users are also able to log out on this page and will be redirected to the home page. 

## No existing review page

![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/no_review_yet.png)

This is the page when there is no existing review of a course for an instructor. In this case, the website will prompt users to submit a new review by clicking "submit new review". If users click "submit new review" but are not signed in, they will be redirected to the login page to sign in, as users must be logged in to submit reviews. 

## Course review page

![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/course.png)
This is the course review page. This page contains the main functionality to address our problem. The review page shows the course review for a particular instructor. Users are able to see the overall ratings and individual reviews for the course of the instructor. Additionally, users can click “submit new review” to be redirected to the new review page. If users click "submit new review" but are not signed in, they will be redirected to the login page to sign in, as users must be logged in to submit reviews.  Lastly, users can choose to “log out” and be redirected to the home page.

## Review submission page

![](https://github.com/CourseVisor/CourseVisor/blob/master/img/prototype/new_submit_autofill.png)

This is the review submission page. When users click the "submit new review" from any specific course review page, the website will direct them to this page and auto-fill the course name and instructor name. In this page, users will be required to give numerical ratings on different aspects of a course such as workload, the number of readings, and grading scheme. After giving numerical ratings, users can select the tags that are relevant for the review and write their own text reviews for the course. When users are done writing the review, they can choose either "submit" to submit the review to "cancel" to leave the page without any submission. Both actions will redirect the user back to the course review page.