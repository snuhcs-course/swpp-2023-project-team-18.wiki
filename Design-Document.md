# Design Document

## Document Revision History
v1 10/08 First submission


## System Architecture


![systemarchitecture](https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/f5f5160f-68d3-446f-a25f-8f535d007f7a)

## API


| API | GET | POST | PUT |
| --- | --- | --- | --- |
| /user/login |  | login |  |
| /user/register |  | register |  |
| /user/logout |  | logout |  |
| /user/info | get user information |  | change nickname |
| /refresh | get new token |  |  |
| /moments | get moments of a certain time period |  |  |
| /moment |  | save a moment and get AI response |  |
| /day-completion |  | create a story instance(no new moments are allowed after this) |  |
| /stories | get stories of a certain time period |  |  |
| /ai-story |  | get AI-generated story based on moments |  |
| /story |  | save a story’s title and content |  |
| /score |  | save a score of a day |  |
| /hashtags | get hashtags of a certain time period | save hashtags of a day |  |
| /emotions | get emotions of a certain time period |  |  |
| /emotion |  | save an emotion of a day |  |
| /search/content | get stories and moments based on string match |  |  |
| /search/hashtag | get stories and moments with a certain hashtag |  |  |
| /search/emotion | get stories and moments with a certain emotion |  |  |
| /search/hashtag-autocomplete | get hashtags based on string match |  |  |
| /nudge | get a nudge for a certain day |  |  |

## Class diagram

### Frontend
![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/84846915-d12a-4a2d-9522-6c3124296d51)

### Backend
![backend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/7878b7ce-b403-4fc4-bff8-59075913db9a)

### Database
![er_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/74da804a-043a-4442-8acb-db8ead4b6568)

## External Libraries
|Library|Description|
| --- |  --- |
|[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart#)| Graph library |
|[AndroidWordCloud](https://github.com/PhilJay/MPAndroidChart#)| Word cloud library |
|[Calendar](https://github.com/kizitonwose/Calendar#)| Calendar library |
|[OpenAI](https://platform.openai.com/docs/introduction)| LLM API |
