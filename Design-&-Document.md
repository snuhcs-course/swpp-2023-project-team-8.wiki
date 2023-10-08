# Revision History
## Current: 1.0

# System Design
## System Architecture
![스크린샷 2023-10-08 14-57-31](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/3101445f-fac7-4b8f-bc9f-c56ba27efb0a)


## Class Diagram & Data Models
### Frontend
![frontend](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/2b04575b-2f5c-4f62-923d-cba8ad06ba51)

### Backend
![backend](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/4555e92e-9f27-47c5-b5d5-0f2c1b64c9fa)


### Data Model
![data](https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/80246502/b035d10d-5146-4c11-b204-491a0c9b8f80)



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