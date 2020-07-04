Welcome to the Jjerbook Wiki! 

You can view our app here: https://jjer.herokuapp.com/signup

## Project Approach 

As a team we decided to build this project using Agile methodology. The reason we agreed to work this way is due to the benefits Agile working provides. An example of this is how we used time-boxed sprints of 2 days to deliver new features on our agreed MVP's. 

As a team we agreed to hold three daily stand-up meetings: 9am, 2pm, 5pm, which included a 2 mins per person round robin.

In our 9am stand-up, each member of the team would explain how they are feeling(emotional checkin), what worked well yesterday, what didn't work well yesterday and what they plan to achieve today. We would also discuss open tickets and how we are feeling with the allocated workload.

In our 2pm stand-up, each member of the team would explain how they are feeling(emotional checkin), what worked well in the morning pairing session, what didn't work well and what they plan to achieve today. We would also discuss open tickets and how we are feeling with the allocated workload.

In our 5pm stand-up, each member of the team would explain how they are feeling(emotional checkin), what worked well in the afternoon pairing session and what didn't work well. We would discuss open tickets and collaboratively discuss tomorrow's work load and what would be achievable. 

To allow all members of the team the chance to lead the project, we allocated [team roles daily](https://docs.google.com/document/d/16YMbgkPV1y3mP5z5rGexmKgbBvklUsb_bDbgFJKngCs/edit). Team roles are allocated to team members randomly by using an array.sample method.

![](https://lh4.googleusercontent.com/nW_yFs4Hu2IfSEEokyas2_gFESgctL2nWzQEJ2Vc8dr39HsbmppAmAqHlHK2F_mtsEsn4HQEVP8EH9A0mqFDQjU2KiVPldOAIH0u343jbBwm78MLPJw1tCk3DMyy606Y8bqUDq4)

Tech Stack:

* Programming Language: Ruby, HTML, CSS
* Web Framework: Ruby on Rails
* Testing Framework: Rspec, Capybara
* CI/CD: Travis
* Database: PostgreSQL, TablePlus
* Gems: Rubocop, Simplecov, BCrypt
* Cloud Platform: Heroku

## Sprint v1

![](https://github.com/Emanuele-20/acebook-rails-template/blob/master/images/Screenshot%202020-07-04%20at%2011.46.50.png?raw=true)

Using Agile methodology we where able to plan the build of our first MVP by breaking down the clients requirements into user stories, creating a mock up and designating the work among team members. As a team we agreed on 2 day sprints and would use the pair programming technique to develop our product. We rotated pairs daily so every member could work and have visibility of the whole code base.

```
As a user
So I can use ‘Acebook’
I would like to be able to sign-up with name, email and password
```
```
As a signed-up user 
So i can use ‘Acebook’
I would like to be able to log-in with email and password
```
```
As a signed-up user
So i can use ‘Acebook’
I would like to be able to make, edit and delete a new post
```

## Sprint Review

Our first sprint went well, delivering all features. We started our sprint on Tuesday morning and finished on Thursday afternoon. One team would focus on user sign up and login, and the other would focus on adding, amending and deleting posts. As well as delivering our user stories, we where able to install [travis](https://travis-ci.org/) to test and deploy our product with confidence, add test coverage by using [ simplecov](https://github.com/colszowka/simplecov), and deploy our app on the [Heroku cloud.](https://jjer.herokuapp.com/signup).

Here is diagrams of the User sign up and login functionality:

![](https://github.com/Emanuele-20/acebook-rails-template/blob/master/images/Screenshot%202020-07-03%20at%2014.44.33.png?raw=true)

Here is a diagram of our MVC:

![](https://github.com/Emanuele-20/acebook-rails-template/blob/master/images/Screenshot%202020-07-03%20at%2015.05.47.png?raw=true)

