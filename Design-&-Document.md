# Revision History
## Current: 1.0

# System Design
## System Architecture
- PP1

## Class Diagram & Data Models
- PP2
### Frontend
- PP2

### Backend
- PP2

## Implementation Details
### API
|Model|Method|URI|
|------|---|---|
|User|POST|/signup|
||GET|/authenticate-email|
||POST|/login|
||POST|/logout|
||GET|/users/{user-id}|
||GET|/users/me|
||PATCH|/users/me|
|Friend|POST|/friends/request|
||POST|/friends/accept|
||GET|/friends|
|Location|GET|/locations/check-in|
||GET|/locations/me|
||GET|/locations/friend|
||GET|/locations/search|
|MeetUp|POST|/meetup|
||GET|/meetup/location-recommendation|
||GET|/meetup/{meetup-id}|
||DELETE|/meetup/{meetup-id}|
|Mission|GET|/missions/clear|
||GET|/missions/completed|
||GET|/missions/incompleted|
||GET|/missions/{mission-id}|


### External Library
- [ ]