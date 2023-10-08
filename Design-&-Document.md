# Revision History
## Current: 1.0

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
![data](https://app.diagrams.net/#G1uIzNIgKI8t9zVApg0TH-Yxgr2cIn9B3B#%7B%22pageId%22%3A%22h-4pkvBzXZQuvuNi-dzR%22%7D)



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
### Acceptance Testing