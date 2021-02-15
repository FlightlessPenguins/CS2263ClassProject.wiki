# System Analysis
## Use Case Diagram
![Use Case Diagram](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UseCaseDiagram.png)

## Use Cases

### 1) Login

| # | User             | # | System                                                        |
|---|------------------|---|---------------------------------------------------------------|
|   |                  | 1 | Shows Login/Register Screen                                   |
| 2 | Inserts Username |   |                                                               |
|   |                  | 3 | Verfies UN and Prompts for PWD, otherwise go to step 1        |
| 4 | Inserts Password |   |                                                               |
|   |                  | 5 | Verifies Password and Shows Dashboard. Otherwise go to step 3 |

<br>

### 2) Create Task

|   | User                                  |   | System                                                                                  |
|---|---------------------------------------|---|-----------------------------------------------------------------------------------------|
| 1 | Selects 'New Task'                    |   |                                                                                         |
|   |                                       | 2 | Shows 'new task' window for info                                                        |
| 3 | Enters info and selects 'Create Task' |   |                                                                                         |
|   |                                       | 4 | If required info is there, create task and close open dashboard. Otherwise go to step 2 |

<br>

### 3) Sort Tasks

|   | User                              |   | System                                      |
|---|-----------------------------------|---|---------------------------------------------|
| 1 | Enters search query in search bar |   |                                             |
|   |                                   | 2 | Locate matching tasks and display in a list |
| 3 | Asks to order the tasks           |   |                                             |
|   |                                   | 4 | Displays Order By popup/menu                |
| 5 | Select option and apply           |   |                                             |
|   |                                   | 6 | Orders tasks based on selected option       |

<br>

### 4) Add Subtask

|   | User                                                              |   | System                                                                                                                                                  |
|---|-------------------------------------------------------------------|---|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | User selects the task that they wish to add subtask to            |   |                                                                                                                                                         |
| 2 | User requests to add a subtask                                    |   |                                                                                                                                                         |
|   |                                                                   | 3 | After checking that the parent task has no parent tasks, the system prompts the user for the priority, title, description, and label(s) of the subtask. |
| 4 | User enters all of the information requested in the previous step |   |                                                                                                                                                         |
|   |                                                                   | 5 | The sytem creates the subtask, making it a child to the task selected in step 1.                                                                        |

<br> 

### 5) Add Task To Section

|   | User                          |   | System                                 |
|---|-------------------------------|---|----------------------------------------|
| 1 | Selects a task                |   |                                        |
|   |                               | 2 | Show Task Info                         |
| 3 | Selects 'Add Task to Section' |   |                                        |
|   |                               | 4 | Request which Section                  |
| 5 | Selects wanted Section        |   |                                        |
|   |                               | 6 | Add Task to section, go back to step 2 |

<br> 

### 6) Change Task Info

|   | User                               |   | System                                         |
|---|------------------------------------|---|------------------------------------------------|
| 1 | User selects task                  |   |                                                |
|   |                                    | 2 | System displays task options                   |
| 3 | User selects change info           |   |                                                |
|   |                                    | 4 | System asks for new data                       |
| 5 | User submits desired modifications |   |                                                |
|   |                                    | 6 | System stores new info and gives confirmation. |

<br> 

### 7) Create Task List

|   | User                               |   | System                                                                                                                                  |
|---|------------------------------------|---|-----------------------------------------------------------------------------------------------------------------------------------------|
|   |                                    | 1 | Displaying User's "Dashboard."                                                                                                          |
| 2 | Asks the app to create a new List. |   |                                                                                                                                         |
|   |                                    | 3 | Prompts the user for a List Name, and a comment.                                                                                        |
| 4 | Submits List Name and Comment.     |   |                                                                                                                                         |
|   |                                    | 5 | Creates a new List with the given name (or lack of one) sets the Dashboard to contain the new (empty) Task List, and returns to step 1. |

<br> 

### 8) Change Section Title

|   | User                                        |   | System                                                             |
|---|---------------------------------------------|---|--------------------------------------------------------------------|
| 1 | User selects section that they want to edit |   |                                                                    |
| 2 | User requests to edit the title             |   |                                                                    |
|   |                                             | 3 | The system requests the new title from the user                    |
| 4 | User inputs new title                       |   |                                                                    |
|   |                                             | 5 | System changes the old title with the new title given by the user. |

<br> 

### 9) Change List Title

|   | User                                               |   | System                                                  |
|---|----------------------------------------------------|---|---------------------------------------------------------|
| 1 | User selects list that they want to edit           |   |                                                         |
| 2 | User asks the System to edit the title             |   |                                                         |
|   |                                                    | 3 | The system prompts the user for the new title           |
| 4 | User gives the system the new title for their list |   |                                                         |
|   |                                                    | 5 | System replaces the lists old title with the new title. |

<br> 

### 10) Archive List

|   | User                                   |   | System                                                                      |
|---|----------------------------------------|---|-----------------------------------------------------------------------------|
| 1 | User asks System to archive their list |   |                                                                             |
|   |                                        | 2 | The system archives the list, making it not appear unless requested by user |

<br> 

### 11) Search Tasks

|   | User                              |   | System                                      |
|---|-----------------------------------|---|---------------------------------------------|
| 1 | Enters search query in search bar |   |                                             |
|   |                                   | 2 | Locate matching tasks and display in a list |
| 3 | Selects a task                    |   |                                             |
|   |                                   | 4 | Shows task info                             |

<br> 

### 12) Filter Tasks

|   | User                     |   | System                                           |
|---|--------------------------|---|--------------------------------------------------|
| 1 | Selects filter           |   |                                                  |
|   |                          | 2 | Displays Filter popup/menu                       |
| 3 | Select options and apply |   |                                                  |
|   |                          | 4 | Applies filter to hide unnecessary items in list |

<br> 

### 13) Reschedule Overdue List

|   | User                                           |   | System                                                        |
|---|------------------------------------------------|---|---------------------------------------------------------------|
| 1 | Tells the app to reschedule all overdue tasks. |   |                                                               |
|   |                                                | 2 | Asks User when they want to reschedule all overdue tasks for. |
| 3 | Responds with desired (if any) due date.       |   |                                                               |
|   |                                                | 4 | Updates all overdue tasks accordingly, and shows results.     |

<br> 

### 14) Open App

|   | User                         |   | System                                                                 |
|---|------------------------------|---|------------------------------------------------------------------------|
| 1 | User opens the Task List App |   |                                                                        |
|   |                              | 2 | Displays Logo for 3-5 seconds, then prompts user to login or register. |

<br> 

### 15) Register New User

|   | User                                      |   | System                                                                                                                                                                                                                        |
|---|-------------------------------------------|---|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Tells the app to register for an account. |   |                                                                                                                                                                                                                               |
|   |                                           | 2 | Prompts the user for a (unique) email address, password, first name, last name, biography, and profile photo.                                                                                                                 |
| 3 | Submits their account information.        |   |                                                                                                                                                                                                                               |
|   |                                           | 4 | If any of the (required) fields (from step 3) are missing, or the email address is already in use, system informs user of such, and goes back to step 2. Otherwise, system creates user account, logs in and takes user Home. |

<br> 

### 16) Reschedule Task

|   | User                                           |   | System                                               |
|---|------------------------------------------------|---|------------------------------------------------------|
| 1 | Tells the app to reschedule a task's due date. |   |                                                      |
|   |                                                | 2 | Asks User when they want to reschedule the task for. |
| 3 | Responds with desired (if any) due date.       |   |                                                      |
|   |                                                | 4 | Updates the task accordingly, and shows results.     |

<br> 

### 17) Update User Info

|   | User                                                       |   | System                                                                                                                                                                                  |
|---|------------------------------------------------------------|---|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Tells the app to update their profile information.         |   |                                                                                                                                                                                         |
|   |                                                            | 2 | Provides user with current profile information, and asks what to update, and with what data.                                                                                            |
| 3 | Enters and submits the (potentially) modified information. |   |                                                                                                                                                                                         |
|   |                                                            | 4 | Updates the User's profile information with the provided (valid) modifications. Any invalid, or missing (required), profile information remains as it was. Then shows User the results. |

<br> 

### 18) Create Section

|   | User                                                      |   | System                                                                               |
|---|-----------------------------------------------------------|---|--------------------------------------------------------------------------------------|
| 1 | Tells the app to create a new Section within a Task List. |   |                                                                                      |
|   |                                                           | 2 | Prompts the user for the new section's information.                                  |
| 3 | Enters and submits the requested information.             |   |                                                                                      |
|   |                                                           | 4 | Creates the new section with the provided information (if any), and takes User Home. |

<br> 

### 19) Move Task To Different Section

|   | User                             |   | System                                                                                               |
|---|----------------------------------|---|------------------------------------------------------------------------------------------------------|
| 1 | Selects task                     |   |                                                                                                      |
|   |                                  | 2 | Shows task info                                                                                      |
| 3 | Selects Move List                |   |                                                                                                      |
|   |                                  | 4 | Prompts for list or list and section                                                                 |
| 5 | Selects a list                   |   |                                                                                                      |
|   |                                  | 6 | Shows sections of that list (Here we should be able to create a new section as well                  |
| 7 | Selects section and then 'Apply' |   |                                                                                                      |
|   |                                  | 8 | Removes task from current list and section, then adds to the new list and section. Returns to step 2 |

<br> 

### 20) Move Task To Different List

|   | User                            |   | System                                                                                   |
|---|---------------------------------|---|------------------------------------------------------------------------------------------|
| 1 | Selects task                    |   |                                                                                          |
|   |                                 | 2 | Shows task info                                                                          |
| 3 | Selects Move List               |   |                                                                                          |
|   |                                 | 4 | Prompts for list or list and section                                                     |
| 5 | Selects a list and then 'Apply' |   |                                                                                          |
|   |                                 | 6 | Removes task from current list and section, then adds to the new list. Returns to step 2 |

<br> 

### 21) Close Program

|   | User                               |   | System                                                                                                  |
|---|------------------------------------|---|---------------------------------------------------------------------------------------------------------|
| 1 | User clicks button to exit program |   |                                                                                                         |
|   |                                    | 2 | System stores relevant data for later use and ends process (or just ends if we require manually saving) |

<br> 

### 22) Logout

|   | User                     |   | System                                                                   |
|---|--------------------------|---|--------------------------------------------------------------------------|
| 1 | User selects Logout User |   |                                                                          |
|   |                          | 2 | System ends relevant processes, stores data, and returns to login screen |

<br> 

### 23) View List Of All Users

|   | Admin                     |   | System                                           |
|---|---------------------------|---|--------------------------------------------------|
| 1 | Asks for a list of users. |   |                                                  |
|   |                           | 2 | Shows the Admin the requested list of all users. |

<br> 

### 24) Reset Password

|   | Admin                                              |   | System                                                          |
|---|----------------------------------------------------|---|-----------------------------------------------------------------|
| 1 | Tells the app to reset a specific User's password. |   |                                                                 |
|   |                                                    | 2 | Prompts Admin for the new password.                             |
| 3 | Submits new password.                              |   |                                                                 |
|   |                                                    | 4 | Updates the user's password accordingly, and informs the Admin. |

<br> 




