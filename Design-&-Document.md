# Revision History
## Current: 2.0
- Rev. 1.0 2023/10/5 - initial version
- Rev. 2.0 2023/10/12 - add structure
- Rev. 2.1 2023/10/20 - update structure
- Rev. 2.2 2023/10/26 - specify framework for test

# System Design
## System Architecture
![스크린샷 2023-10-08 14-57-31](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/3101445f-fac7-4b8f-bc9f-c56ba27efb0a)


## Class Diagram & Data Models
### Frontend
![frontend](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/117d4abb-d5e5-4384-9ea0-4a9befa57e59)

### Backend
![backend](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/368cca65-b39d-4b1a-94ee-f20344063c5c)



### Data Model
![data](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/4bebd805-0b21-4a89-b96a-82ca9b90717d)

### Structure
![android](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/70f93b84-728c-40b3-8689-71b1ff7e57d0)


## Implementation Details
### API
|Model|Method|URI|
|------|---|---|
|User|POST|/signup|
||GET|/verification-email|
||GET|/verify?code=\<verification-code\>|
||POST|/login|
||POST|/logout|
||GET|/users/{user-id}|
||GET|/users/me|
||PATCH|/users/me|
|Friend|POST|/friends/add|
||GET|/friends/requests|
||POST|/friends/accept|
||POST|/friends/decline|
||GET|/friends|
||DELETE|/friends/{user-id}|
|Location|GET|/locations/check-in|
||GET|/locations/me|
||GET|/locations/friends|
||GET|/locations/search|
|MeetUp|POST|/meetup|
||GET|/meetups/location-recommendation|
||GET|/meetups/{meetup-id}|
||DELETE|/meetups/{meetup-id}|
|Mission|GET|/missions/completed|
||GET|/missions/incompleted|
||GET|/missions/{mission-id}|


### External Library
#### Frontend
- [Jetpack Compose](https://developer.android.com/jetpack/compose?hl=ko)
- [Android Room](https://developer.android.com/jetpack/androidx/releases/room?hl=ko)
- [Retrofit](https://square.github.io/retrofit/)

#### Backend
- [Ruby On Rails](https://rubyonrails.org/)
- [Sidekiq](https://rubyonrails.org/)

## Testing Plan
### Unit Testing & Integration Testing
After implementing the code in each iteration, we will do a unit test to check if it works normally. Integration tests will test multiple modules at once to see if the service works as desired. From simply sending a request for one api and checking the response, you can check the overall operation by sending several api in the order in which you planned according to the operation scenario of the service.
The test code will provide an intuitive view of the test operation by dividing the detailed description and content into conditional, execution, and result.
We'll use `rspec` to test backend and `JUnit` or `kotest` for testing client.
 

### Acceptance Testing
Rather than considering the software's internal structure or implementation method, we will test it from a real user's perspective. It will be conducted in a black box test format that does not care about software internal code. By clearly understanding the requirements and smooth communication between users and developers, the end goal will be to ensure that software developed based on user stories actually meets the needs of users.