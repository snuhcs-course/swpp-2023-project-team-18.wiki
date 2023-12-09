# Design Document

## Document Revision History
* **v1 10/08** First submission  
* **v2 10/21** Revise API structure, backend class diagram, and frontend class diagram  
* **v3 11/5** Revise API structure, backend class diagram, front diagram. Add testing plans  
* **v4 11/15** Add a user test plan  
* **v5 11/16** Update external libraries (TagCloud & Jamo). Update API URIs to match current status (remove API for emotion search & change hashtag and content search URIs to plural). Update user test plan by adding more specific details.  
* **v6 11/19** Update all class diagrams.
* **v7 11/29** Update API documents and some class diagrams. 
* **v8 12/09** Update architecture diagram and testing results.

## System Architecture


![systemarchitecture](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/system_architecture_final.png)

## API

| API | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- |
| /api/user/register |  | register |  |  |
| /api/user/login |  | login |  |  |
| /api/user/token/verify |  | verify token |  |  |
| /api/user/token/refresh | get new token |  |  |  |
| /api/user/info | read user information |  | update user nickname |  |
| /api/writing/moments/ | get moments of a certain time period | save a moment and get AI response |  |  |
| /api/writing/day-completion/ |  | create a story instance(no new moments are allowed after this) |  |  |
| /api/writing/stories/ | get stories of a certain time period | save a story’s title and content |  | Delete Certain day story (ONLY FOR DEVELOPMENT)  |
| /api/writing/ai-story/ | get AI-generated story based on moments |  |  |  |
| /api/writing/score/ |  | save a score of a day |  |  |
| /api/writing/hashtags/ | get hashtags of a certain time period | save hashtags of a day |  |  |
| /api/writing/emotions/ | get emotions of a certain time period | save an emotion of a day |  |  |
| /api/writing/nudges/ | get the nudge for a certain day |  |  |  |
| /api/writing/nudges/mark/ |  | mark a nudge as deleted |  |  |
| /api/writing/search/contents/ | get stories and moments based on string match |  |  |  |
| /api/writing/search/hashtags/ | get stories and moments with a certain hashtag |  |  |  |
| /api/writing/search/hashtags/complete/ | get hashtags based on string match |  |  |  |

## Class diagram

### Frontend
This is whole class diagram on our project.

#### Blueprint
![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/frontend%20(5).drawio.png)

#### Login-Register view simple structure
_Omitted UI states, ViewModelFactory and other unnecessary classes_

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/LoginRegisterView%20(4).drawio.png) 

#### Write view simple structure
_Omitted UI states, ViewModelFactory and other unnecessary classes_

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/WriteView%20(5).drawio.png)

#### Month view simple structure
_Omitted UI states, ViewModelFactory and other unnecessary classes_

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/MonthView%20(4).drawio.png)  

#### Search view simple structure
_Omitted UI states, ViewModelFactory and other unnecessary classes_

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/SearchView%20(4).drawio.png)

#### User info view simple structure
_Omitted UI states, ViewModelFactory and other unnecessary classes_

![frontend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/UserInfoView%20(5).drawio.png)

### Backend
_Omitted the model relations part. Refer to the E-R diagram for model relations._

![backend_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/backend%20(5).drawio.png)

### Database
![er_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/er%20(5).drawio.png)

## External Libraries
|Library|Description|
| --- |  --- |
|[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart#)| Graph library |
|[TagCloud](https://github.com/oleksandrbalan/tagcloud#)| Word cloud library |
|[Calendar](https://github.com/kizitonwose/Calendar#)| Calendar library |
|[OpenAI](https://platform.openai.com/docs/introduction)| LLM API |
|[Jamo](https://pypi.org/project/jamo#)| Hangul decomposition |



## Testing Plan

### **Unit Test & Integration Test**

- **Objective:** To validate each unit of the software performs as designed and To verify that different modules or services used by the application work well together.
- **Framework:**
    - Frontend : Android studio JUnit4
    - Backend : Django's test framework
    - Integration : Espresso
- **Coverage Goal:**
    - Backend : > 80%
- **Test range**
    - Frontend : Visibility, operations, and contents of buttons and text fields 
    - Backend : API calls

### **User Study** ###

- **Objective:** To check the increase in the number and quality of diary writing experiences after using this application
- **Method:** Deployment study of 1 week (excluding weekends)
    - 1 short pretest survey measuring the frequency of diary writings before the use of application
    - 1 short survey after a week of application usage. 
    - Compares the results of the first and second survey for each individual
- **Survey questions**
    - Self-rating on diary usage (the number of diaries written in a week rated in the first and second survey)
    - Usefulness of the app (rated with 5 point Likert scale in the second survey)
    - User satisfaction with AI responses (rated with 5 point Likert scale in the second survey)
    - User satisfaction with nudges (rated with 5 point Likert scale in the second survey)
- **Goal:** over 30% of increase rate

### **Testing Results** ###
**Frontend**: Implemented test classes are listed

|  |  |
|---|---|
| **unit test:<br>API call** | <ul><li>LoginViewModelTest</li><li>RegisterViewModelTest</li><li>TodayViewModelTest</li><li>DailyViewModelTest</li><li>GetStoryUseCaseTest</li><li>SaveScoreUseCaseTest</li><li>MonthViewModelTest</li><li>SearchViewModelTest</li><li>StatViewModelTest</li><li>UserInfoViewModelTest</li></ul> |
| **unit test:<br>utilities** | <ul><li>CalendarUtilsTest</li><li>EmotionMapTest</li><li>TimeConverterTest</li></ul> |
| **UI test** | <ul><li>LoginRegisterActivityTest</li><li>LoginActivityTest</li><li>RegisterActivityTest</li><li>WriteViewFragmentTest</li><li>MonthViewFragmentTest</li><li>SearchViewFragmentTest</li><li>StatViewFragmentTest</li><li>UserInfoViewFragmentTest</li></ul> |

**Backend**: Overall test coverage of **98%**  
![backend_coverage](https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/coverage.png)