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

Please refer to the [requirements wiki page](https://github.com/CourseVisor/CourseVisor/wiki/Requirements).

