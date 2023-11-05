# Design Document

## Document Revision History
v1 10/08 First submission  
v2 10/21 Revise API structure, backend class diagram, and frontend class diagram  
v3 11/5 Revise API, backend class diagram, front diagram. Add testing plans

## System Architecture


![systemarchitecture](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/systemarchitecture.png)

## API


| API | GET | POST | PUT |
| --- | --- | --- | --- |
| /user/login |  | login |  |
| /user/register |  | register |  |
| /logout |  | logout |  |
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
- Authentication (Login & Register)
![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/frontend-auth.drawio.png)

- Main  
_The classes associated with MainActivity also use values provided by AuthenticationRepository._

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/Iter3_frontend_class_diagram.png)

### Backend
_Omitted the model relations part. Refer to the E-R diagram for model relations._  
_Completed classes are colored red._
![backend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/Iter3_frontend_class_diagram.png)

### Database
![er_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/Iter3_backend_class_diagram.png)

## External Libraries
|Library|Description|
| --- |  --- |
|[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart#)| Graph library |
|[AndroidWordCloud](https://github.com/alhazmy13/AndroidWordCloud#)| Word cloud library |
|[Calendar](https://github.com/kizitonwose/Calendar#)| Calendar library |
|[OpenAI](https://platform.openai.com/docs/introduction)| LLM API |


## Testing Plan

### **Unit Test & Integration Test**

- **Objective:** To validate each unit of the software performs as designed and To verify that different modules or services used by the application work well together.
- **Framework:**
    - Frontend : Android studio JUnit4
    - Backend : Django's test framework
    - Integration : Espresso
- **Coverage Goal:**
    - Frontend : > 30%
    - Backend : > 80%
- **Test range**
    - Frontend : Login, Register, Moment write, Transition between activities and fragments, Button and textfields.
    - Backend : API calls

Since we only became aware of and began implementing test-driven development (TDD) in the middle of iteration 3, we were unable to apply it to our previous work.

Fortunately, we have considered a lot of corner cases and have taken measures to address them on both the client and server sides. Of course, we conducted manual testing, but there may be cases we did not notice. Therefore, we incorporated unit testing at a later stage. This means that the test coverage on the client side is low because it would require rewriting all the code with testing in mind.

From Iteration 4, we are going to apply TDD policy on all new features and bug fixes. This will ensure that every new piece of code is accompanied by a set of tests, which will be written before the actual code, to guide the development process. This approach will help us to not only catch issues early but also to document the behavior of our system more thoroughly.

On the server side, the code behaves deterministically within requests, which allowed us to implement backend tests more easily and achieve very high test coverage. We will continue to refine our testing practices and aim to bring the client-side test coverage up to par with the server side.
