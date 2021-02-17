# Acceptance Tests
Here you'll find our acceptance test criteria corresponding to each of the Use Cases defined in [Systems Analysis](../System-Analysis).

## Use Case 1 Login:

__GIVEN:__ <br>
A user with ID 1234 has an account.

__WHEN:__ <br>
User 1234 gives correct credentials.

__THEN:__ <br>
The account is logged in.

### Use Case 1.1 Login:

__GIVEN:__ <br>
A user does not have an ID.

__WHEN:__ <br>
User gives credentials.

__THEN:__ <br>
A popup says "The username or password was incorrect".

### Use Case 1.2 Login:

__GIVEN:__ <br>
A user with ID 7346 has an account.

__WHEN:__ <br>
User 7346 gives incorrect credentials.

__THEN:__ <br>
A popup says "The username or password was incorrect".
---
## Use Case 2 Create Task:

__GIVEN:__ <br>
A user with ID 2222 is logged in.

__WHEN:__ <br>
User 2222 selects create task.

__AND:__ <br>
User 2222 uses "Make Cookies" as the title.

__AND:__ <br>
User 2222 chooses "Today" as task due.

__THEN:__ <br>
A task named "Make Cookies" is created.

__AND:__ <br>
Task "Make Cookies" is added to the "General" (Unnamed) list.

### Use Case 2.1 Create Task:

__GIVEN:__ <br>
A user with ID 2121 is logged in.

__AND:__ <br>
"At Home" is a list.

__AND:__ <br>
"Cooking" is a section.

__WHEN:__ <br>
User 2121 selects create task.

__AND:__ <br>
User 2121 uses "Make Cookies" as the title.

__AND:__ <br>
User 2121 chooses "Today" as task due.

__AND:__ <br>
User 2121 enters "At Home" for the list.

__AND:__ <br>
User 2121 enters "Cooking" for the section.

__THEN:__ <br>
A task named "Make Cookies" is created.

__AND:__ <br>
Task "Make Cookies" is added to section cooking.

### Use Case 2.2 Create Task:

__GIVEN:__ <br>
A user with ID 2020 is logged in.

__AND:__ <br>
"At Home" is a list.

__AND:__ <br>
"Cooking" is not a section.

__WHEN:__ <br>
User 2020 selects create task.

__AND:__ <br>
User 2020 uses "Make Cookies" as the title.

__AND:__ <br>
User 2020 chooses "Today" as task due.

__AND:__ <br>
User 2020 enters "At Home" for the list.

__AND:__ <br>
User 2020 enters "Cooking" for the section.

__THEN:__ <br>
A task named "Make Cookies" is created.

__AND:__ <br>
Section "Cooking" is created inside "At Home".

__AND:__ <br>
Task "Make Cookies" is added to section cooking.

### Use Case 2.3 Create Task:

__GIVEN:__ <br>
A user with ID 2323 is logged in.

__AND:__ <br>
"At Home" is not a list.

__AND:__ <br>
"Cooking" is not a section.

__WHEN:__ <br>
User 2323 selects create task.

__AND:__ <br>
User 2323 uses "Make Cookies" as the title.

__AND:__ <br>
User 2323 chooses "Today" as task due.

__AND:__ <br>
User 2323 enters "At Home" for the list.

__AND:__ <br>
User 2323 enters "Cooking" for the section.

__THEN:__ <br>
A task named "Make Cookies" is created.

__AND:__ <br>
List "At Home" is created.

__AND:__ <br>
Section "Cooking" is created inside "At Home".

__AND:__ <br>
Task "Make Cookies" is added to section cooking.
---
## Use Case 3 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 109.

__AND:__ <br>
A Task List with ID 11.

__AND:__ <br>
User asked to sort by Task name.

__WHEN:__ <br>
User selects a new sorting order (asc).

__THEN:__ <br>
Sorts Tasks by Name, alphabetically, from A to Z.

### Use Case 3.1 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 119.

__AND:__ <br>
A Task List with ID 13.

__AND:__ <br>
User asked to sort by Task name.

__WHEN:__ <br>
User selects a new sorting order (desc).

__THEN:__ <br>
Sorts Tasks by Name, alphabetically, from Z to A.

### Use Case 3.2 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 129.

__AND:__ <br>
A Task List with ID 14.

__AND:__ <br>
User asked to sort by Task Priority.

__WHEN:__ <br>
User selects a new sorting order (asc).

__THEN:__ <br>
Sorts Tasks by priority, from low to high.

### Use Case 3.3 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 119.

__AND:__ <br>
A Task List with ID 13.

__AND:__ <br>
User asked to sort by Task Priority.

__WHEN:__ <br>
User selects a new sorting order (desc).

__THEN:__ <br>
Sorts Tasks by priority, from low to high.

### Use Case 3.4 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 109.

__AND:__ <br>
A Task List with ID 11.

__AND:__ <br>
User asked to sort by Task deadline.

__WHEN:__ <br>
User selects a new sorting order (asc).

__THEN:__ <br>
Sorts Tasks by deadline, from 01/01/0001 to 12/31/9999.

### Use Case 3.5 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 119.

__AND:__ <br>
A Task List with ID 13.

__AND:__ <br>
User asked to sort by Task deadline.

__WHEN:__ <br>
User selects a new sorting order (desc).

__THEN:__ <br>
Sorts Tasks by deadline, from 12/31/9999 to 01/01/0001.

### Use Case 3.6 Sort Tasks:

__GIVEN:__ <br>
A logged-in user with ID 109.

__AND:__ <br>
Conditions from the other Sort Tasks Tests are met.

__WHEN:__ <br>
User changes Task Lists, or changes screens to a task list.

__THEN:__ <br>
Sorts Tasks according to last sorting order, or Task Name (asc) if none found.
---
## Use Case 4 Add Subtask:

__GIVEN:__ <br>
A logged-in user with ID 4000.

__AND:__ <br>
A list titled "Baking Projects" with task titled "make cake".

__WHEN:__ <br>
The user requests to add a subtask to "make cake" titled "buy eggs", with medium priority, description "make cake for Elliot's birthday" and label "baking needs".

__THEN:__ <br>
A new subtask called "make cake" with appropriate title, priority, description, and label is generated under "Baking Projects.

__AND:__ <br>
User 4000 is returned home where their list "Baking projects" is displayed.

### Use Case 4.1 Add Subtask:

__GIVEN:__ <br>
A logged-in user with ID 4001.

__AND:__ <br>
A list titled "Baking Projects" with task titled "make cake" that has subtask titled "buy flour".

__WHEN:__ <br>
The user requests to add a subtask to "buy flour".

__THEN:__ <br>
User 4001 is informed that this action cannot be carried out because the task "buy flour" is already a subtask of "make cake".

__AND:__ <br>
User 4001 is returned home where their list "Baking projects" is displayed.
---
## Use Case 5 Logout:

__GIVEN:__ <br>
A user with ID 5555 is currently logged in.

__WHEN:__ <br>
The user requests to log out.

__THEN:__ <br>
The system exits user 5555 to related menu.

__AND:__ <br>
System returns to the login screen.

### Use Case 5.1 Logout:

__GIVEN:__ <br>
An admin with ID 5151 is currently logged in.

__WHEN:__ <br>
The admin requests to log out.

__THEN:__ <br>
The system exits admin 5151 to related menu.

__AND:__ <br>
System returns to the login screen.
---
## Use Case 6 Change Task Info:

__GIVEN:__ <br>
A logged-in user with ID 6666.

__AND:__ <br>
A new task name "Do some stuff and/or things."

__AND:__ <br>
Any/all of priority, description, due date are "" or null.

__WHEN:__ <br>
User requests to update a task.

__THEN:__ <br>
The app updates the task with ID 1 with the name "Do some stuff and/or things.", and other non-null data is saved to its corresponding field.

__AND:__ <br>
System returns to the Task List.

### Use Case 6.1 Change Task Info:

__GIVEN:__ <br>
A logged-in user with ID 6111.

__AND:__ <br>
A task with ID 1 and new name "" or null.

__WHEN:__ <br>
User with ID 1 requests to update a task.

__THEN:__ <br>
The app doesn't update the task with ID 1.

__AND:__ <br>
Informs user "Please submit a Todo item Name".

__AND:__ <br>
System returns to Update Task.
---
## Use Case 7 Create Task List:

__GIVEN:__ <br>
A logged-in user with ID 7000.

__AND:__ <br>
Data: A List Name ("Do stuff") and a Comment ("Some comment").

__WHEN:__ <br>
User with ID 7000 requests a new Task List.

__THEN:__ <br>
A new task list is created with the provided data under the profile of user with ID 7000. Task Name is "Do stuff", Comment is "Some comment".

__AND:__ <br>
Shows user with ID 112 their newly created Task List in the Home screen.

### Use Case 7.1 Create Task List:

__GIVEN:__ <br>
A logged-in user with ID 7001.

__AND:__ <br>
Data: An empty List Name ("" or void) and an empty Comment ("" or void).

__WHEN:__ <br>
User with ID 7001 requests a new Task List.

__THEN:__ <br>
A new task list is created with the default name and comment ("" or void (tbd)) under the profile of user with ID 7001.

__AND:__ <br>
Shows user with ID 7001 their newly created Task List in the Home screen.
---
## Use Case 8 Change Section Info:

__GIVEN:__ <br>
A logged-in user with ID 8000.

__AND:__ <br>
A list "Cleaning" with section "bathroom" that has a short description "Various cleaning jobs that need to be done around the house."

__WHEN:__ <br>
User 8000 requests to change the section title to "kids' bathroom."

__THEN:__ <br>
The section title "bathroom" is replaced with "kids' bathroom" and the list with the updated section is displayed.

## Use Case 8.1 Change Section Info:

__GIVEN:__ <br>
A logged-in user with ID 8111.

__AND:__ <br>
A list "Exercise" with section "Upper body" that has no description.

__WHEN:__ <br>
User 8111 requests to change the section description to "Exercises to increase upper body strength."

__THEN:__ <br>
The section description is updated from nothing to "Exercises to increase upper body strength."
---
## Use Case 9 Change List Info:

__GIVEN:__ <br>
A logged-in user with ID 9000.

__AND:__ <br>
A list titled "March to-do" with description "Tasks that need to be completed in March".

__WHEN:__ <br>
User 9000 requests to change the list title to "March Projects".

__THEN:__ <br>
The list title "March to-do" is replaced with "March Projects."

__AND:__ <br>
User 9000 is returned home where their list "March Projects" is displayed.

## Use Case 9.1 Change List Info:

__GIVEN:__ <br>
A logged-in user with ID 9111.

__AND:__ <br>
A list "Plant Maintenance" with description "stuff for the plants".

__WHEN:__ <br>
User 9111 requests to change the list's description to "Tasks that need to be completed to keep the plants healthy."

__THEN:__ <br>
The section description is updated from "stuff for the plants" to "Tasks that need to be completed to keep the plants healthy."  

__AND:__ <br>
User 9000 is returned home where their list "Plant Maintenance" is displayed.
---
## Use Case 10 Archive List:

__GIVEN:__ <br>
A logged-in user with ID 1010.

__AND:__ <br>
A non-archived list titled "Calculus Homework" .

__WHEN:__ <br>
User 1010 requests to archive "Calculus Homework."

__THEN:__ <br>
List "Calculus Homework" is archived.

__AND:__ <br>
User 1010 is returned home where their list "Calculus Homework" is no longer displayed.

### Use Case 10.1 Archive List:

__GIVEN:__ <br>
A logged-in user with ID 1111.

__AND:__ <br>
An archived list titled "Biology Lab".

__WHEN:__ <br>
User 1111 searches for list "Biology Lab"  and requests to archive it.

__THEN:__ <br>
The user is informed that the list "Biology Lab" cannot be archived.

__AND:__ <br>
User 1111 is returned home where their list "Biology Lab" is still not displayed.
---
## Use Case 11 Search Tasks:

__GIVEN:__ <br>
A user with ID 1100 is logged in.

__WHEN:__ <br>
User 1100 enters "Feed" into search.

__THEN:__ <br>
Results including the string "Feed" are displayed.
---
## Use Case 12 Filter/Sort Tasks:

__GIVEN:__ <br>
A user with ID 1200 is logged in.

__WHEN:__ <br>
User 1200 selects "Recent" to search.

__THEN:__ <br>
Results ordering the most recent to least are displayed.

### Use Case 12.1 Filter/Sort Tasks:

__GIVEN:__ <br>
A user with ID 1201 is logged in.

__WHEN:__ <br>
User 1201 selects "Completed" to search.

__THEN:__ <br>
Results filtering "Completed" are displayed.

### Use Case 12.2 Filter/Sort Tasks:

__GIVEN:__ <br>
A user with ID 1202 is logged in.

__WHEN:__ <br>
User 1202 selects "Completed" to search.

__AND:__ <br>
User 1202 selects "Recent" to search.

__THEN:__ <br>
Results filtering "Completed" are displayed sorted by "Recent".
---
## Use Case 13 Reschedule Overdue Task List:

__GIVEN:__ <br>
A logged in user with ID 1300.

__AND:__ <br>
User wants to reschedule tasks 1 week from now (now being Feb 15, 2021).

__WHEN:__ <br>
User with ID 1300 requests to reschedule all overdue tasks.

__THEN:__ <br>
All overdue tasks from the selected user ID with ID 1300 (and no other users) are rescheduled for Feb 22, 2021.

__AND:__ <br>
Shows user with ID 1300 all of their tasks in Home.

### Use Case 13.1 Reschedule Overdue Task List:

__GIVEN:__ <br>
A logged in user with ID 1300.

__AND:__ <br>
User wants to reschedule for a specific date, but date isn't formatted correctly: "1/y/2021".

__WHEN:__ <br>
User with ID 1300 requests to reschedule all overdue tasks.

__THEN:__ <br>
No changes are made to the user's tasks.

__AND:__ <br>
Informs user "The reschedule date submitted had an invalid format. Submit with "mm/dd/yyyy".

__AND:__ <br>
Returns to reschedule the "Overdue List".

### Use Case 13.2 Reschedule Overdue Task List:

__GIVEN:__ <br>
A logged in user with ID 1300.

__AND:__ <br>
User wants to reschedule for a specific date, but left the date empty ("" or null - shouldn't be possible).

__WHEN:__ <br>
User with ID 1300 requests to reschedule all overdue tasks.

__THEN:__ <br>
No changes are made to the user's tasks.

__AND:__ <br>
Informs user "The reschedule date wasn't specified. Submit with "mm/dd/yyyy".

__AND:__ <br>
Returns to reschedule the "Overdue List".
---
## Use Case 14 Open App:

__GIVEN:__ <br>
No presumptions made.

__WHEN:__ <br>
User opens the app (Todo List Manager).

__THEN:__ <br>
Displays our Logo for 3 seconds, then shows the "Login/Register" screen.
---
## Use Case 15 Register New User:

__GIVEN:__ <br>
A valid and unique email address "watkbran@isu.edu".

__AND:__ <br>
A valid password "password", a first name "Bob", last name "Bob's last name", A biography "Did some stuff", and an uploaded profile photo "someguy.png"

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
A new account is created, with fields email, password, first name, last name, bio, and photo all initialized with the provided corresponding data.

__AND:__ <br>
Takes user to their Home, an empty task list.

### Use Case 15.1 Register New User:

__GIVEN:__ <br>
A valid and unique email address "watkbran@isu.edu".

__AND:__ <br>
An invalid password "", a first name "Bob", last name "Bob's last name", A biography "Did some stuff", and an uploaded profile photo "someguy.png"

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
Informs user "You must enter a password".

__AND:__ <br>
Returns to the registration page.

### Use Case 15.2 Register New User:

__GIVEN:__ <br>
A user exists with email "watkbran@isu.edu".

__AND:__ <br>
A invalid or non-unique email address "guy.edu" or "watkbran@isu.edu", A valid password "password", a first name "Bob", last name "Bob's last name", A biography "Did some stuff", and an uploaded profile photo "someguy.png"

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
Informs user "You must enter a valid and unique email address".

__AND:__ <br>
Returns to the registration page.

### Use Case 15.3 Register New User:

__GIVEN:__ <br>
A logged in user with ID 1500.

__AND:__ <br>
A valid and unique email address "watkbran@isu.edu", A valid password "password", a first name "Bob", last name "Bob's last name", A biography "Did some stuff", and an uploaded profile photo "someguy.png"

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
Current user is logged out.

__AND:__ <br>
A new account is created, with fields email, password, first name, last name, bio, and photo all initialized with the provided corresponding data.

__AND:__ <br>
Takes user to their Home, an empty task list.

### Use Case 15.4 Register New User:

__GIVEN:__ <br>
A valid and unique email address "watkbran@isu.edu".

__AND:__ <br>
A valid password "password", a first name "" or null, last name "Bob's last name", A biography "Did some stuff", and an uploaded profile photo "someguy.png".

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
Informs user "You must enter a name."

__AND:__ <br>
Returns to the registration page.

### Use Case 15.5 Register New User:

__GIVEN:__ <br>
A valid and unique email address "watkbran@isu.edu".

__AND:__ <br>
A valid password "password", a first name "Bob", last name "" or null, A biography "Did some stuff", and an uploaded profile photo "someguy.png".

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
Informs user "You must enter a last name."

__AND:__ <br>
Returns to the registration page.

### Use Case 15.5 Register New User:

__GIVEN:__ <br>
A valid and unique email address "watkbran@isu.edu".

__AND:__ <br>
A valid password "password", a first name "Bob", last name "" or null, A biography "Did some stuff", and an uploaded profile photo "someguy.png".

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
Informs user "You must enter a last name."

__AND:__ <br>
Returns to the registration page.

### Use Case 15.6 Register New User:

__GIVEN:__ <br>
A missing biography or profile photo.

__AND:__ <br>
A valid password "password", a first name "Bob", last name "Bob's last name", and an uploaded profile photo "someguy.png".

__WHEN:__ <br>
User requests to register for a new account.

__THEN:__ <br>
A new account is created, with fields email, password, first name, last name, bio, and photo all initialized with the provided corresponding data. Any empty ("" or null) data is saved as "" (or null).

__AND:__ <br>
Takes user to their Home, an empty task list.
---
## Use Case 16 Reschedule Task:

__GIVEN:__ <br>
A logged in user with ID 1600.

__AND:__ <br>
User wants to reschedule a task (ID 21) 1 week from now (now being Feb 15. 2021).

__WHEN:__ <br>
User (ID 1600) requests to reschedule a task (ID 21).

__THEN:__ <br>
The user's (ID 1600) task (ID 21) date is rescheduled for Feb 22, 2021.

__AND:__ <br>
Shows user (ID 1600) their updated Task (ID 21).

## Use Case 16.1 Reschedule Task:

__GIVEN:__ <br>
A logged in user with ID 1601.

__AND:__ <br>
User wants to reschedule a task (ID 21) for a specific date, but date isn't formatted correctly: "1/y/2021".

__WHEN:__ <br>
User requests to reschedule a task (ID 21).

__THEN:__ <br>
The user's (ID 1601) task (ID 21) date is rescheduled for Feb 22, 2021.

__AND:__ <br>
Informs user "The reschedule date submitted had an invalid format. Submit with "mm/dd/yyyy".

 __AND:__ <br>
Returns user (ID 1601) to the Edit Task screen for Task ID 21.

## Use Case 16.2 Reschedule Task:

__GIVEN:__ <br>
A logged in user with ID 1602.

__AND:__ <br>
User wants to reschedule a task (ID 21) for a specific date, but left the date empty.

__WHEN:__ <br>
User requests to reschedule task ID 21.

__THEN:__ <br>
The user's (ID 1601) task (ID 21) date is rescheduled for Feb 22, 2021.

__AND:__ <br>
Informs user (ID 1601) "The reschedule date wasn't specified. Submit with "mm/dd/yyyy".

 __AND:__ <br>
Returns user (ID 1601) to the Edit Task screen for Task ID 21.
---
## Use Case 17 Update User Info:

__GIVEN:__ <br>
A logged in user with ID 1700.

__AND:__ <br>
Same conditions as "Register New User".

__WHEN:__ <br>
User requests to update their profile information.

__THEN:__ <br>
Same conditions as "Register New User", except on a failed attempt, it should return user to their profile page, instead of the Register page.
---
## Use Case 18 Create Section:

__GIVEN:__ <br>
A logged in user with ID 1800.

__AND:__ <br>
A task list (ID 36).

__WHEN:__ <br>
User requests creation of new List Section.

__AND:__ <br>
User enters section name "Some section".

__AND:__ <br>
User enters section description "descript".

__THEN:__ <br>
Creates a new section for user (ID 1800), with name "Some section", and description "descript", within the task list (ID 36).

__AND:__ <br>
Shows user (ID 1800) their newly created, empty, section.

### Use Case 18.1 Create Section:

__GIVEN:__ <br>
A logged in user with ID 1801.

__AND:__ <br>
A task list (ID 36).

__WHEN:__ <br>
User requests creation of new List Section.

__AND:__ <br>
User enters no section name or description.

__THEN:__ <br>
Creates a new section for user (ID 1801), with name "", and description "", within the task list (ID 36).

__AND:__ <br>
Shows user (ID 1800) their newly created, empty, section.
---
## Use Case 19 Move Task to Different Section:

__GIVEN:__<br>
A user with ID 1900 is logged in.

__AND:__<br>
"Make Brownies is a task, "At Home" is a list, "Cooking" is a section.

__WHEN:__ <br>
User 1900 opens task "Make Brownies", selects Move Section", selects "At Home for list, and selects "Cooking" for section.

__THEN:__ <br>
Task "Make Brownies" is moved to section "Cooking" in list "At Home".
---
## Use Case 20 Move Task to Different List:
__GIVEN:__<br>
A user with ID 1900 is logged in.

__AND:__<br>
"Make Brownies is a task, "At Home" is a list, "Cooking" is a section.

__WHEN:__ <br>
User 1900 opens task "Make Brownies", selects Move List, and selects "At Home" for list.

__THEN:__ <br>
Task "Make Brownies" is moved to list "At Home".
---
## Use Case 21 Close App:

__GIVEN:__<br>
The program is open.

__AND:__<br>
A user is not logged in.

__WHEN:__ <br>
The user clicks the X button.

__THEN:__ <br>
The program closes.

### Use Case 21.1 Close App:

__GIVEN:__<br>
The program is open.

__AND:__<br>
A user ID 2121 is logged in.

__WHEN:__ <br>
The user clicks the X button.

__THEN:__ <br>
The code interrupts.

__AND:__ <br>
The program closes.

### Use Case 21.2 Close App:

__GIVEN:__<br>
The program is open.

__AND:__<br>
An admin with ID 0212 is logged in.

__WHEN:__ <br>
The admin clicks the X button.

__THEN:__ <br>
The code interrupts.

__AND:__ <br>
The program closes.

### Use Case 21.3 Close App:

__GIVEN:__<br>
The program is open.

__AND:__<br>
A user with ID 0213 is logged in.

__WHEN:__ <br>
The user clicks a programmed exit button.

__THEN:__ <br>
The button sends an interrupt command.

__AND:__ <br>
The program closes.

### Use Case 21.4 Close App:

__GIVEN:__<br>
The program is open.

__AND:__<br>
An admin with ID 0214 is logged in.

__WHEN:__ <br>
The admin clicks a programmed exit button.

__THEN:__ <br>
The button sends an interrupt command.

__AND:__ <br>
The program closes.
---
## Use Case 22 View List of All Users:

__GIVEN:__ <br>
A logged in admin user with ID 0220.

__WHEN:__ <br>
Admin user (ID 0220) requests a list of all registered users.

__THEN:__ <br>
Displays list of all registered (non-admin) users.

### Use Case 22.1 View List of All Users:

__GIVEN:__ <br>
A logged in admin user with ID 0221.

__AND:__ <br>
There are no (non-admin) users.

__WHEN:__ <br>
Admin user (ID 0220) requests a list of all registered users.

__THEN:__ <br>
Inform admin "No users found".
---
## Use Case 23 Reset Password:

__GIVEN:__ <br>
A logged in admin user with ID 0230.

__AND:__ <br>
A user with ID 9930.

__AND:__ <br>
A new password "newpass".

__WHEN:__ <br>
Admin requests a password reset for user (ID 9930).

__THEN:__ <br>
Change user's password to "newpass".

__AND:__ <br>
Inform admin "Password successfully changed to 'newpass.'"

### Use Case 23.1 Reset Password:

__GIVEN:__ <br>
A logged in admin user with ID 0230.

__AND:__ <br>
An invalid user with ID 9804.

__AND:__ <br>
A new password "newpass".

__WHEN:__ <br>
Admin requests a password reset for user (ID 9804).

__THEN:__ <br>
Inform admin "User not found."
