## First Prototype (Project Part 4)

The first prototype of Quirks will focus on the core habit and profile functionality of the app. This includes core habit features such as creation and modification, and profile features such as habit history, and habit tracking. 

Deliverables will include:
* Quirks Code Base
* Code Documentation
* Test Cases
* Object Oriented Design Document
* Reuse Statement

&nbsp;

### User Stories to be implemented:

| Use Case Number  | Use Case  | User Story  |  Description |
|:-:|---|---|---|
| 1  | Create_New_Habit | 01.01.01 | As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start. |
|   |   | 01.02.01 | As a participant, I want a habit to have a plan for what days of the week it should regularly occur. |
|   |   | 01.06.01 | As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters. |
| 2 | View_Habit | 01.03.01 | As a participant, I want to view a given habit and its details. |
| 3 | Edit_Habit | 01.04.01 | As a participant, I want to edit the details of a habit of mine. |
| 4 | Delete_Habit | 01.05.01 | As a participant, I want to delete a habit of mine. |
| 5 | My_Habits_Today | 01.07.01 | As a participant, I want to see what habits I need to do today. |
| 6 | All_My_Habits | 01.08.01 | As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan. |
| 7 | Post_Habit_Event | 02.01.01 | As a participant, I want to add a habit event to my habit history when I have done a habit as planned. |
|   |   | US 02.02.01  | As a participant, I want a habit event to have an optional comment of no more than 20 characters. |
| 8 | Add_Photo_Habit_Event  | 02.03.01  | As a participant, I want a habit event to have an optional photograph to record what happened. |
|  |   | 02.07.01 | As a system administrator, I want the storage for each photographic image to be under 65536 bytes. |
| 9 | View_Habit_Event  | 02.04.01 | As a participant, I want to view a given habit event and all its available details. |
| 10 | Edit_Habit_Event | 02.05.01 | As a participant, I want to edit the details of a habit event of mine. |
| 11 | Delete_Habit_Event  | 02.06.01 | As a participant, I want to delete a habit event of mine. |

| 13  | Habit_Profile  | 03.01.01 | As a participant, I want to be uniquely identifiable. |
| 14 | Filter_Habit_History  | 04.01.01  | As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first). |
|   |   | 04.02.01 | As a participant, I want to filter my habit history list to show only a particular type of habit. |
|   |   | 04.03.01  | As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word. |

&nbsp;

&nbsp;

## Second Prototype (Project Part 5)

The second prototype of Quirks will add user-to-user interaction and location tracking to the app. This will include features such as the ability to follow a user, get a user's habits, and attach a location to each habit.
This prototype will be the release-ready version of the application.

Deliverables will include:
* Quirks Code Base
* Code Documentation
* Test Cases
* Updated Textual User Stories and Use Cases
* Object Oriented Design Document
* Documented Release Plans 
* Reuse Statement
* Live Demo
* Video Demo

&nbsp;

### User Stories to be implemented:
| Use Case Number  | Use Case  | User Story  |  Description |
|:-:|---|---|---|
| 14 | Follow_Friend  | 05.01.01 | As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event. |
| 15 | Permission_for_Friend  | 05.02.01 | As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event. |
| 16 | View_List_of_Habits_Statuses | 05.03.01 | As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title. |
| 17 | Add_Location_To_Habit_Event  | 06.01.01 | As a participant, I want to optionally attach my current location to a habit event. |
| 18 | Filter_Habit_Event_Location | 06.02.01 | As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list. |
|   |   | 06.03.01 | As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following. |
| 19 | Highlight_Events | 06.04.01 | As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location. |
| 20 | Offline_Behaviour | 07.01.01 | As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event. |
| 21 | Trophy_Hunt | 08.01.01 | As a participant, I want to log a habit event and have chance to receive a tradable rare trophy. |