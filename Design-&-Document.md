# Revision History
## Current: 1.0

# System Design
## System Architecture
- PP1

## Class Diagram & Data Models
### Frontend
[![](https://github.com/sggithi/Seonyam/assets/80246502/fb41e032-6eec-4746-a7ba-5bd88bd82a22)](https://github.com/sggithi/Seonyam/assets/80246502/edf6b60d-13b8-4a06-83cf-938722fc2b49)

### Backend
- PP2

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
- [ ]