# I'm IN

Authors: Prash Moishe and Clare
## Project Description

Problem statement:
I want to organise an event but I need to take deposits first.

Summary
An events management App that takes payment to show that the invitee is able to attend the event.

Objectives.
#### Objective 1:
Become comfortable with the stack we will use at work and push ourselves to learn more.

#### Objective 2:
Build an Application with User Driven Development at the heart of decision. This needs to solve a problem and be guided with feedback from end users. 


## Process
1. We started by brainstorming problems that friends and family had and then looked for solutions to those problems.

2. We narrowed down the solutions to ensure we would be able to use the MERN stack to solve them.

3. We prepared a backlog of work broken down into EPIC's.

4. We then broke those EPIC's down even further into User stories.

5. We prioritised these User stories based on the benefit they would have for the end users

6. We effort scored these user stores

7. We then selected what would suffice for a Minimum Viable Product and put this into our Sprint Backlog

8. We decided to have 2 day sprints and worked through the user stories.

9. During the sprint we had daily stand ups to ensure we were all on the right track. In these stand ups we would say what we are doing, what we have done and if we had any blockers. Our stand ups would be no longer than 15 minutes.

10. At the end of sprint we would have a retrospective that would allow us to state what we did well, what we could improve and what we should continue doing.

11. After retrospective we would gather Feedback from potential users to understand what we should bring into our following sprint.

#### MVP - Minimum Viable Product
We decided to build an event management application that allows an Event organiser to Manage events.
This application allows organisers to create events, add participants and send invitations to those participants. On receiving the invitation the participants can respond if they want to attend or not and this is logged for the organiser to see.

#### Additional
Organisers can set add their payment information via pay pal to take payment from the participants. Once the payment has been processed by us, we then update the status of the participants attendance to 'IN'. If they do not set a payment the invitee just needs to respond IN to attend.

#### User feedback

Sprint 1:
- They liked the simple design
- Asking about personalisation/ login
- Event name
- They intuitively worked there way through the app
- Unable to distinguish boxes on mobile
- Layout of boxes on mobile
- Phone number rather than number
- Form validation

Sprint 2:
- Payment is important
- Payment due date would be required to ensure they pay in time so they can cancel the event if necessary 

Sprint 3:
- Incorrect amount.
- Can you pay in other ways than Pay Pal.
- Looks slick
- Formatting for sms
- Formatting for fields
- Option for payment and direct link to pay was considered something beyond basic use and useful extra.

Sprint 4:
- process is very streamlined and makes the task very efficient. 
- Definitely would save time. 
- Users very happy about the process being straightforward and simple. 
- One place access for viewing events, sending invites and viewing status was considered very useful. 

## Payment Spike
We filled our backlogs based on user feedback and one particular problem that users had with the app is that they would need payment to ensure that the invitee was defiantly IN rather than just texting back IN.

We first experimented with SMS payment but found that this would cost allot to implement and was mostly used but the Gaming industry as they could charge high fees. This did not sit well with the end user so we created a payment mechanism through Pay Pal as it was an easy and secure way for the invitees to pay.

This allowed us to hold payment and then we would simply have a payout option for the Event manager to ask us for payment of the full amount. An additional feature we would add in future would be to make the payment automatic but this solution still solves the core issue and we did not get much fight back from users as it still solves the core problem.

## Tools used
#### Dependencies
Mongo DB - MongoDB is a database management system. Instead of using tables and rows as in relational databases, the MongoDB architecture is made up of collections and documents.
Express - is a web application framework for Node.js,
React - JavaScript library for building user interfaces.
NodeJS - Server side Java script
HTML - Hypertext Markup Language
CSS - Cascading Style Sheets
Twilio - User to send SMS's
Paypal API - We used this API to take payments through Pay pal.
Axios - We used this to make HTTP requests from Node.js
bcrypt - a password hashing function
Nodemon - This monitors any changes to code and automatically restarts the server.
shortid - We used this to generate short ID's
concurrently - We used this to run both the front end and back end servers concurrently.
body-parser - We used this to parse JSON.

#### Testing
Enzime
Mocha
Chai
selenium-webdriver
chromedriver
npm -

#### Management Tools
[Trello Board](https://trello.com/b/S6DTHlO4/final-project-plan)

## Authors

- Clare Jolly - [ClareJolly](https://github.com/ClareJolly)

- Prashant Raniga - [Prashantraniga](https://github.com/Prashantraniga)

- Moishe Barnes - [bmoishe](https://github.com/bmoishe)
