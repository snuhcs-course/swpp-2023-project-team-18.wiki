# Design Document

## Document Revision History
v1 10/08 First submission  
v2 10/21 Revise API structure, backend diagram, and frontend diagram


## System Architecture


![systemarchitecture](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/systemarchitecture.png)

## API

| API | GET | POST | PUT |
| --- | --- | --- | --- |
| /api/user/register |  | register |  |
| /api/user/login |  | login |  |
| /api/user/token/verify |  | verify token |  |
| /api/user/token/refresh | get new token |  |  |
| /api/user/info | read user information |  | update user nickname |
| /api/moments/ | get moments of a certain time period | save a moment and get AI response |  |
| /api/day-completion/ |  | create a story instance(no new moments are allowed after this) |  |
| /api/stories/ | get stories of a certain time period | save a story’s title and content |  |
| /api/ai-story/ |  | get AI-generated story based on moments |  |
| /api/score/ |  | save a score of a day |  |
| /api/hashtags/ | get hashtags of a certain time period | save hashtags of a day |  |
| /api/emotions/ | get emotions of a certain time period | save an emotion of a day |  |
| /api/search/content | get stories and moments based on string match |  |  |
| /api/search/hashtag | get stories and moments with a certain hashtag |  |  |
| /api/search/emotion | get stories and moments with a certain emotion |  |  |
| /api/search/hashtag-autocomplete | get hashtags based on string match |  |  |
| /api/nudge | get a nudge for a certain day |  |  |


## Class diagram

### Frontend
- Authentication (Login & Register)
![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/frontend-auth.drawio.png)

- Main  
_The classes associated with MainActivity also use values provided by AuthenticationRepository._

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/frontend-main.drawio.png)

### Backend
_Omitted the model relations part. Refer to the E-R diagram for model relations._  
_Completed classes are colored red._
![backend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/backend.drawio.png)

### Database
![er_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/er.drawio.png)

## External Libraries
|Library|Description|
| --- |  --- |
|[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart#)| Graph library |
|[AndroidWordCloud](https://github.com/alhazmy13/AndroidWordCloud#)| Word cloud library |
|[Calendar](https://github.com/kizitonwose/Calendar#)| Calendar library |
|[OpenAI](https://platform.openai.com/docs/introduction)| LLM API |
