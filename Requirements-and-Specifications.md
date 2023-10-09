# Requirements & Specification

## Document  Revision History

v1 10/08 First submission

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

|  | 하루콩 | 답다 | 모먼트 (Ours) |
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

### User Stories

- As a registered user, I can access my data properly, so that I can record moments and see previous journey.
    - Scenario: Access user’s diary data
    - Given that user give proper id and password
    - When user has run this application
    - Then user can get view data from server and can be able to see contents
- As an avid recorder user, I can write about daily events, thoughts, and emotions, so that I can remember them days after.
    - Scenario: Written moments should be properly saved and displayed in the “write tab”
    - Given that the user logged in, previously wrote down two moments, and wrote one moment more
    - When the user finished writing the moment
    - Then the user should be able to see three moments in the “write tab”
- As a user who is not accustomed to writing a diary, I can jot down moments (short memos) anytime I want, so that I can start writing a story (long summarized diary) from very short form.
    - Scenario: Writing a  story.
    - Given the user has written moments and pressed “하루 마무리하기” button, and writes diary
    - When the user saves the diary
    - Then the diary should be saved.
- As a user who wants to get warm encouragement from others about what I have written, I can get reaction from the AI about my moments (short memos), so that I can feel comfort and supported.
    - Scenario: The user wants to write a short message and get the corresponding response.
    - Given that the user is logged in and my phone is connected to internet
    - when the user clicks a 'write' icon, write their moment and click the ‘complete’ button
    - then they will be given appropriate emotional responses from the service.
- As a user who wants to summarize my past few weeks, I can get statistics of my emotions or hash tags from my stories (long summarized diary), so that I can get a brief view of them intuitively.
    - Scenario: Statistics should be correctly displayed.
    - Given the user has navigated to statistics tab
    - When the user selects “this month” option
    - Then the user can see statistics of this month
- As a user who wants to get emotional support about things I am going through, I can get a nudge(Al’s message based on moments of last few days) when I turn on the application, so that I can feel emotional support.
    - Scenario: A nudge should be correctly displayed.
    - Given the user has written moments in last few days
    - When the user turns on the application for the first time during the day
    - Then the user can see the message displayed
    

## Non-functional Requirements

- ***data loading latency***: It shouldn't take more than 5 seconds on any screen that needs to show diary data.
- ***AI response latency***: It shouldn't take longer than 30 seconds for a user to enter a moment and receive a response from the AI.

## User interface Requirements
[figma](https://www.figma.com/file/BQpD6rMiknUFgE39LgQZBQ/Moment?type=design&node-id=0%3A1&mode=design&t=8O55WNhd2SbNtOFI-1)
### Calendar Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/3746a249-0baa-4bc9-9544-e977fbb265b3" width="80%"/>

### Menu Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/d9218b86-059e-4841-ba21-61a07415b55c" width="100%"/>

### Statistics Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/63eaf403-3447-47e0-b236-d17322431b8b" width="100%"/>

### Moment Writing Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/1a04ccd3-03de-44e9-afd4-a6e2bd8411d8" width="100%"/>

### Finish Day Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/2d0cb710-2b34-40c2-9fda-290acc7f4153" width="100%"/>

### Login Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/21fb9913-8e07-48ac-8fb2-8db9e10db694" width="100%"/>

### Settings Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/219e3708-770b-420e-aea9-f4eeebfdf94c" width="100%"/>

### No Internet Connection Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/245679f8-f1c4-45eb-8f6d-0848c7dda6f8" width="50%"/>

### Search Screen
<img src = "https://github.com/snuhcs-course/swpp-2023-project-team-18/assets/85988844/fe03ddf1-69ac-43e4-a3bd-e5670eea5a81" width="100%"/>
