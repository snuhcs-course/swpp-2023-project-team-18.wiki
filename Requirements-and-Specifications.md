# Requirements & Specification

## Document  Revision History

* v1 10/08 First submission  
* v2 11/07 Update user stories  
* v3 11/09 Remove a user story on search feature and add a user story on calendar  
* v4 11/16 Update a user story on nudge feature - add a word "intermittently"  
* v5 11/19 Update Statistics and Search screen. Add Nudge screen.
* v6 11/29 Update UI design figures.
* v7 12/09 Add references for other competitive apps.

## Project Abstract

Many people use journaling as a tool to understand themselves by writing down their own thoughts and feelings. However, when we write a diary
at the end of the day, the thoughts and feelings we experience during
the day are often diluted and forgotten. In addition, writing the
whole diary at once can be difficult for some people. Our app will
let users to write their thoughts and feelings they experience during
the day right at the moment. The user will get an AI-generated
response that gives mental support to them. At the end of the day,
the user can write a diary based on what they have written during the
day. They can also select an emotion that represents the overall
feeling they felt throughout the day. Instead of writing a diary by
themselves, they can get an AI-generated diary which will be helpful
for users who are not used to journaling and/or feel pressured about
writing one. Furthermore, statistics based on the emotions chosen each
day will be shown, which will be helpful to understand one’s own
feelings. Finally, users can get an AI-generated message based on their recent diaries.

## Customer

- A person who is interested in journaling
- A person who wants to record their vivid thoughts and emotions every moment.
- A person who wants comfort and support through quick responses to their thoughts and emotions.
- A person who is not accustomed to writing a diary to summarize the day.

## Competitive Landscape

|  | [하루콩](https://play.google.com/store/apps/details?id=com.bluesignum.bluediary&hl=ko&gl=US) | [답다](https://play.google.com/store/apps/details?id=com.lguplus.macaring&hl=en_US) | 모먼트 (Ours) |
| --- | --- | --- | --- |
| AI response | X | O | O |
| real-time AI response | X | X | O |
| emotion statistics | O | X | O |
| intuitive calendar view | O | O | O |
| cute character | O | O | X |


## Functional Requirements

### Use Cases

|<div style="width:200px"> goal </div>| <div style="width:100%">To organize your records for the day and generate data to summarize your day</div> |
| --- | --- |
| primary actor | user who wants to record the day |
| precondition | user has logged in and has written moments |
| success end | the summary is saved |
| failure end | the summary is not saved |
| trigger | the user presses “하루 마무리하기” button |
| main success scenario | 1. the user enters account and password <br>2. the user presses “하루 마무리하기” button<br>3. the use sees a text box where they can write a post summarizing their day.<br>4. If they wants, they can ask the AI to write a summary of their day.<br>5. The user selects an emotion and write hashtags for the day.<br>6. When finished, the user presses the Save button.<br>7. The user selects a score on a 5-point scale to rate how they spent their day. |
| extensions (error scenarios) | None |
| variations (alternative scenarios) | 2a. If no moments were created during the day, “하루 마무리하기” button will be inactivated and the user cannot press it.<br>3a. They can write their own summary and hashtag, and choose the sentiment of the day, instead of asking the AI to write for them. |

| <div style="width:200px"> goal </div> |<div style="width:100%"> to retrospect past emotions</div>  |
| --- | --- |
| primary actor | user who want to retrieve stats |
| precondition | There must be a previously written record |
| success end | User can access appropriate statistics |
| failure end | User cannot access appropriate statistics |
| trigger | User moves to statistics page |
| main success scenario | 1. User enters account and password.<br>2. System verifies and logs user in.<br>3. System presents a ‘stat’ icon in the main page.<br>4. User clicks the icon.<br>5. System displays stats for emotions and hashtags for past one week.<br>6. The user can choose to display stats for one week or one month. |
| extensions (error scenario) | 3a. nothing to show in the stats page<br>3a.1 only maintain the structure of the page, and make the elements such as graphs blank |
| variations (alternative scenarios) | None |

### User Stories - Final

- As a user who is not accustomed to writing a diary, I can jot down moments (short memos) anytime I want, so that I can start writing a story (long summarized diary) from very short form.
    - Scenario: The user wants to write a diary based on their “moments”.
    - Given that the user has written moments and pressed “하루 마무리하기” button, and written diary with the aid of the AI
    - When the user saves the diary
    - Then the diary should be saved.
- As a user who wants to get warm encouragement from others about what I have written, I can get reaction from the AI about my moments (short memos), so that I can feel comfort and supported.
    - Scenario: The user wants to write a short message and get the corresponding response.
    - Given that the user is logged in and their phone is connected to internet
    - When the user clicks a 'add' icon, writes moments and clicks the ‘submit’ button
    - Then the user will be given appropriate emotional responses from the service.
- As a user who wants to summarize my past few weeks, I can get statistics of my emotions or hash tags from my stories (long summarized diary), so that I can get a brief view of them intuitively.
    - Scenario: The user wants to observe how emotions have changed in the past.
    - Given the user has navigated to statistics tab
    - When the user selects period option
    - Then the user can see statistics of corresponding period
- As a user who wants to get emotional support about things I am going through, I can get a nudge intermittently (Al’s message based on stories of last few days) when I turn on the application, so that I can feel emotional support.
    - Scenario: The user wants to hear warm words based on the diary written so far.
    - Given the user has written stories in last few days
    - When the user turns on the application for the first time during the day
    - Then the user may see the message displayed.
- As a user who wants to retropect past records, I can navigate through past diaries so that I can access appropriate records.
    - Scenario: The user wants to find past diaries.
    - Given the user has written diaries in the past
    - When the user presses the selected day in the calendar
    - Then the user can see a diary written on the selected day.
    

## Non-functional Requirements

- ***data loading latency***: It shouldn't take more than 5 seconds on any screen that needs to show diary data.
- ***AI response latency***: It shouldn't take longer than 30 seconds for a user to enter a moment and receive a response from the AI.

## User interface Requirements
### Register & Login Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/LoginView.png" width="100%"/>

### Moment Writing Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/MomentWriteView.png" width="100%"/>

### Finish Day Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/FinishDayView.png" width="100%"/>

### Nudge Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/NudgeView.png" width="50%"/>

### Menu Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/MenuView.png" width="100%"/>

### Calendar Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/CalendarView.png" width="80%"/>

### Statistics Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/StatView.png" width="100%"/>

### Search Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/SearchView.png" width="100%"/>

### User Info Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/blob/main/docs/images/SettingsView.png" width="100%"/>
