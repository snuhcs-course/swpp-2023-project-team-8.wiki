# Revision History
## Current: 3.0
- Rev. 1.0 2023/10/5 - initial version
- Rev. 2.0 2023/10/12 - add structure
- Rev. 2.1 2023/10/20 - update structure
- Rev. 2.2 2023/10/26 - specify framework for test
- Rev. 3.0 2023/12/03 - Add test coverage and report
- Rev. 3.1 2023/12/03 - Update Implementation Details - API

# System Design
## System Architecture
<img width="1458" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/5947051d-4bdb-4d15-9e08-d3759ff311b8">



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
|User|POST|/users|
||POST|/verification_mails|
||POST|/auth/login|
||GET|/users/:id|
||GET|/users/search?email=\<keyword\>|
||DELETE|/users/:id|
||GET|/users/:user_id/pending_requests|
|Friend|POST|/friends|
||GET|/friends|
||POST|/friends/:id/confirm|
||GET|/friends/nearby|
||DELETE|/friends/:id|
|Location|GET|/check_ins|
||POST|/check_ins|
|MeetUp|POST|/meet_ups|
||GET|/meetups|
||GET|/meetups/:id|
|Place|GET|/places/recommend|
||GET|/places|
||POST|/places|
||GET|/places/:id|
||PATCH/PUT|/places/:id|
||DELETE|/places/:id|
|Mission|GET|/missions|
||POST|/missions/:id/mark_completed|


### External Library
#### Frontend
- [Jetpack Compose](https://developer.android.com/jetpack/compose?hl=ko)
- [Android Room](https://developer.android.com/jetpack/androidx/releases/room?hl=ko)
- [Retrofit](https://square.github.io/retrofit/)
- [Hilt](https://developer.android.com/training/dependency-injection/hilt-android?hl=ko#hilt-and-dagger)

#### Backend
- [Ruby On Rails](https://rubyonrails.org/)
- [Sidekiq](https://rubyonrails.org/)

## Testing Plan
### Unit Testing & Integration Testing
After implementing the code in each iteration, we will do a unit test to check if it works normally. Integration tests will test multiple modules at once to see if the service works as desired. From simply sending a request for one api and checking the response, you can check the overall operation by sending several api in the order in which you planned according to the operation scenario of the service.
The test code will provide an intuitive view of the test operation by dividing the detailed description and content into conditional, execution, and result.
We'll use `rspec` to test backend and `JUnit` for testing client.

#### Testing Report - Unit Test

*Project name: Backend*

Whole: 53.49%

|File|Coverage|Covered|Missed|Total|
|:--|--:|--:|--:|--:|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/application_controller.rb|81.25%|13|3|16|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/authentication_controller.rb|0.0%|0|15|15|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/check_ins_controller.rb|100.0%|10|0|10|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/friends/nearby_controller.rb|75.0%|3|1|4|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/friends_controller.rb|44.44%|8|10|18|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/missions_controller.rb|0.0%|0|8|8|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/places_controller.rb|0.0%|0|10|10|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/users/pending_requests_controller.rb|0.0%|0|14|14|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/users_controller.rb|66.67%|16|8|24|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/controllers/verification_mails_controller.rb|100.0%|12|0|12|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/mailers/application_mailer.rb|100.0%|3|0|3|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/mailers/mail_verification_token_mailer.rb|100.0%|5|0|5|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/application_record.rb|100.0%|2|0|2|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/check_in.rb|100.0%|7|0|7|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/concerns/id_in_ordered.rb|0.0%|0|6|6|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/friendship.rb|100.0%|8|0|8|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/mail_verification_token.rb|100.0%|19|0|19|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/mission.rb|66.67%|4|2|6|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/place.rb|0.0%|0|4|4|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/place/snu_adapter.rb|0.0%|0|23|23|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/region.rb|100.0%|1|0|1|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/user.rb|100.0%|18|0|18|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/user/authenticatable.rb|100.0%|6|0|6|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/user/check_inable.rb|100.0%|10|0|10|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/user/friendable.rb|100.0%|27|0|27|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/models/user_mission.rb|57.14%|4|3|7|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/services/list_place.rb|0.0%|0|16|16|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/services/recommend_places.rb|0.0%|0|20|20|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/app/validators/snu_mail_validator.rb|100.0%|5|0|5|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/lib/application_http_client.rb|0.0%|0|17|17|
|/Users/heka1024/workspace/swpp-2023-project-team-8/backend/lib/hash_utils.rb|100.0%|3|0|3|

#### Report

<img width="1403" alt="스크린샷 2023-12-03 오후 8 11 06" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/af2d73b3-17ed-4349-a140-85b8bcb024f0">
<img width="1433" alt="스크린샷 2023-12-03 오후 8 11 13" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/aa0e189c-b825-454f-b80d-b2ce713e8c98">
<img width="1425" alt="스크린샷 2023-12-03 오후 8 11 19" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/086f1c93-8f5a-4fb2-96b1-f7fb8f213e8f">
<img width="1404" alt="스크린샷 2023-12-03 오후 8 11 27" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/8ee5b27e-da21-4f8e-be26-db8d764054ed">
<img width="1426" alt="스크린샷 2023-12-03 오후 8 11 34" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/4d4ab039-e29f-4975-b5d9-ed0a8b06a6e7">
<img width="1428" alt="스크린샷 2023-12-03 오후 8 11 40" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/9967b2e3-f856-4bd3-81ac-12fafc6ef935">

#### Testing Report - Client
*Coverage*
<img width="1491" alt="스크린샷 2023-12-03 오후 8 25 59" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/8b82b9ec-974b-4ec8-8932-99c01fd1ca74">

*Report*
<img width="1421" alt="스크린샷 2023-12-03 오후 8 24 40" src="https://github.com/snuhcs-course/swpp-2023-project-team-8/assets/44280450/1da74df6-5248-471c-b2b5-536af9763619">


### Acceptance Testing
Rather than considering the software's internal structure or implementation method, we will test it from a real user's perspective. It will be conducted in a black box test format that does not care about software internal code. By clearly understanding the requirements and smooth communication between users and developers, the end goal will be to ensure that software developed based on user stories actually meets the needs of users.