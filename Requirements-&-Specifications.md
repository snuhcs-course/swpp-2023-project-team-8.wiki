# Requirements & Specifications

## Revision History
Rev. 1.0 2023/10/5 - initial version

## Project Abstract
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When I take classes at school, I sometimes feel like I want to meet my friends. I want to make an appointment with my friend, or I want to run into my friend by chance while walking down the street. I also want to know where my friends live even if I don't meet them in person. However, since each of my friends takes different subjects, it is difficult to know where they are currently. This problen was solved by sharing the location with friends without having to ask them where they are every time. 'ShafShaf' app will be an app that increases interaction between people within Seoul National University. If you are inside Seoul National University, you can find out the current location of your friends by displaying your location and the locations of your friends inside Seoul National University on the map. Sharing your location with friends will help you build friendships. You can schedule meetings with friends through the app. Additionally, there is a function that generates a notification when a friend is nearby and a function that allows you to collect badges through various missions.

## Customer
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Our target is all students attending Seoul National University. Specifically, it is aimed at students who can disclose their location to their friends and want to be more active in meeting with friends.

## Competitive Landscape
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Our services support 'Location sharing', 'Creating a meeting', 'Friend notification nearby', and 'Mission', comparison with other services such as 'Life360', 'Zenly'.
<br><br>
![11](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/113297078/fbe0a11d-9ed0-40aa-ae3a-ab61250f2fd5)

## Functional Requirements
### Register & Login
* **User Stories:**<br>
As a user, I want to create an account for the app.<br>
As a user, I want to log in the app. <br>
As a user, I want to revise my password if I forgot it.<br>
As a user, I want to see my password input.

* **Use Case:** Registering for the app

 Actor: User (a university member)<br>
 Preconditions:  The user doesn’t have an existing account and wishes to register for the app.

Flow:
1. The user fills in their email address and password. 
2. The user clicks “Register” button. 
3. The system stores the data and registers the user for the app. 

Alternative Flow: 
If the email address and password do not meet the required format, the systems alerts the users to correct it.

* **Use Case:**  Log in the app.

Actor: User (a university member) <br>
Preconditions: The user has an account for the app and wishes to log in. 
Flow: 
1. The user fills in their email address and password. 
2. The user clicks “Login” button. 
3. The system checks the provided data against the data in the database, and if they match, access is granted 

Alternative Flow: 
If the email address and password do not exist in the database, then the system will alert the user to correct them.

### Main view
* **User Stories:**<br>
As a user, I want to see friends around my location<br>
As a user, I want to see a friend’s detail information<br>
As a user, I want to delete a friend in detail infromation view

* **Use Case:** See friends around me and view a friend’s information

Actor: User (a university member)

Flow:
1. The user navigates to the main map view
2. The user clicks marker decorated by another user’s thumbnail 
3. The system overlay detail information of a user

* **Use Case:**  Delete friend from detailed view

Actor: User (a university member)<br>
Preconditions: Actor and delete target is already friend

Flow:
The user navigates detail view of user
The user clicks the marker
Actor can destroy friendship

### Friends list, search, add
* **User stories:**<br>
As a user, I want to see my current number of friend.<br>
As a user, I want to search other people.<br>
As a user, I want to add additional friend.

* **Use Case:** See my friend, search friend, add friend.

Actor: user(a university member)

Flow:
1. The user click the search button
2. The user click the add button
3. The user scroll friend menu

### Meetup

* **User Stories:**<br>
As a user, I want to create a meetup with my friends, So that we can gather and interact in person.<br>
As a user, I want to easily tag or invite friends to the meetup, So that they are informed and can participate.<br>
As a user, I want to see location recommendations when creating a meetup, So that we can choose a convenient spot for everyone.<br>
As a user, I want to view detailed information about the recommended locations, So that I can make an informed decision about the meetup spot.

* **Use Case:** Creating a Meetup

Actor: User (a university member) <br>
Preconditions: The user is logged in and has friends added on the app.
Flow:
1. User navigates to the “Create Meetup” feature.
2. User fills in meetup details (e.g., date, time, description, etc.)
3. User tags or invites friends to the meetup.
4. System fetches and displays location recommendations.
5. User selects a location from the recommendations or sets a custom spot.
6. User finalizes and shares the meetup details with the tagged friends.
Alternative Flow:If the user is not satisfied with the recommended locations, they can search for and select an alternative location.<br>
Postconditions: The meetup is created and all tagged friends receive an invitation/notification.

* **Use Case:** Viewing and Accepting a Meetup Invitation

Actor: Friend of the Meetup Creator <br>
Preconditions: Friend is logged in and has received a meetup invitation.
Flow:
1. Friend receives a notification about the new meetup.
2. Friend navigates to the “Meetups” tab to view the invitation and details.
3. Friend views the meetup details, including date, time, location, and participants.
4. Friend accepts the invitation
Alternative Flow: Friend may decline the invitation <br>
Postconditions: Their status (accepted/declined) is updated and visible to the meetup creator and other participants.

### Notification of nearby friends
* **User Stories:**<br>
As a user, I want to meet a friend near me

* **Use Case:** A notification appears when a friend is nearby

Actor: User (a university member) <br>
Preconditions: When turning on the main view page

Flow:
1. If a friend is within 10 m of the user's location, a notification will appear
2. Notifications let the user’s know which friends are nearby
3. The user can delete the notification text by directly pressing the close button or it will be automatically deleted when the friend move out of the 10 m radius

### Mission & Badge
* **User Stories:**<br>
As a user, I want to achieve missions and get badges.<br>
As a user, I want to see my badges.<br>
As a user, I want to read details about missions and badges.

* **Use Case:** Checking existing missions

Actor: User (a university member)

Flow:
1. The user navigates to the missions menu.
2. The user clicks each missions to view detail.
3. The system displays detailed information about the mission

* **Use Case:**  Checking badges earned from missions. 

Actor: User (a university member) <br>
Preconditions: The user has completed some missions.

Flow:
1. The user navigates to the badges menu.
2. The user clicks on each badge to view details.
3. The system displays detailed information about the badges.


### User Stories
* **User Stories:**<br>

1. I want to work on a team project project with my team members at the same time on the campus.<br>
If you are close, I would like to meet each other and do assignments in the same case.<br>
(Given) The user has already logged in and the team members met in class.<br>
(When) The user wants to add friends to each other.<br>
(Then) You add friends to each other.

2-1. The team members who have been added as friends would like to decide when to meet next time.<br>
(Given) Friends have been added to each other.<br>
(When) Each person accidentally checks their cell phones after class. Ensure that your team members are close. Attempt to create MeetUp.<br>
(Then) The application recommends places to meet each other in school.

2-2. The team members who have been added as friends would like to decide when to meet next time.<br>
(Given) Friends have been added to each other.<br>
(When) Each one is moving around on the campus after class. The alarm goes off because they are close to each other.<br>
(Then) Create MeetUp and decide where to meet and meet.

3. Team members have not decided where to meet each other. I'd like to decide where to meet.<br>
(Given) We have confirmed that the team members are close to each other.<br>
(When) Team members have not decided where to meet each other. I'd like to decide where to meet using the application's recommended function. Attempt to create MeetUp.<br>
(Then) The application recommends a place to meet each other on the school campus.

4. Team members want to create a final MeetUp.<br>
(Given) When I created MeetUp, I wrote a title, date, and description and invited friends.<br>
(When) Select the recommended location yourself and press the Create button.<br>
(Then) Final MeetUp has been created.

5. As a user, I want to achieve missions and get badges.<br>
(Given) The user has already logged in.<br>
(When) As a user, I want to see my badges and to view detail. The user navigates to the missions menu.<br>
(Then) The application shows details and missions.




## Non-functional Requirements
**1. Usability**<br>
The app should feature a user-friendly interface with intuitive navigation to ensure users can smoothly create meetups, find friends, and use other functionalities without confusion.<br>
**2. Performance**<br>
The app must be able to handle simultaneous usage by multiple users without compromising on speed or performance. Latency should be minimized, particularly in features that involve real-time location tracking and communication, to provide a seamless user experience.<br>
**3. Availability**<br>
The app should be available for use 24/7, ensuring users can create meetups and interact without interruption. The system should guarantee a high percentage (e.g., 99.5%) of uptime, factoring in any planned maintenance or unexpected downtimes.<br>
**4. Scalability**<br>
With the potential for a growing user base and increased data load, the app must be designed to scale seamlessly. This entails being able to manage more users, data, and transactions in the future without impacting the current performance and user experience.<br>
**5. Security**<br>
User data, especially involving location and personal communication, must be securely stored and transmitted. Implement robust authentication mechanisms, data encryption, and compliance with data protection regulations (like GDPR) to safeguard user privacy and security.<br>
**6. Compatibility**<br>
The app must be compatible with various versions of Android OS and adapt to different screen sizes and resolutions. This ensures that the app is accessible to users with different devices and OS versions.<br>
**7. Reliability**<br>
The app should function reliably under all conditions and provide consistent results. Error handling should be robust, providing useful error messages and logs to diagnose and resolve issues promptly. In the case of failure, the app should be able to recover gracefully without data loss.<br>
**8. Maintainability**<br>
The codebase should be structured and documented in a way that allows for easy maintenance and future updates. Adopting best practices and design patterns will ensure that the system can be updated, bugs can be fixed, and new features can be added with minimal effort.<br>
**9. Data Integrity**<br>
Data related to user profiles, meetups, and communications should be accurate and consistent across the system. Implementing validations and checks will ensure that the data stored and retrieved maintains its integrity and truthfulness.<br>
**10. Localization and Internationalization**<br>
Even though the app is primarily designed for a specific university, consider designing it in a way that supports localization and internationalization, especially considering the diversity of students and potentially, different campuses in international locations.


## User Interface Requirements
![12](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/113297078/9ed0dc42-89fa-4167-bc69-8453ac7395f4)
