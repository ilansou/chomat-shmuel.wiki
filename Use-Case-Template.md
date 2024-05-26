## View Events
_**Name:**_ View Events 

_**Brief Description:**_ This use case involves users viewing upcoming events in the community.

_**Actors:**_ User, Database.
 
_**Preconditions:**_ The user is on the homepage of the website. 

_**Basic Flow:**_ When a user enters the website or that the user selects the "Events" tab from the navigation menu. The system displays a list of upcoming events, sorted by date. The user identifies an event of interest and clicks on it. The system presents the details of the event: title, description, date and time, location, and any accompanying media (image or video). When the date of the event has passed the event will be automatically removed.

_**Alternate Flow:**_ None. 

_**Exception Flows:**_ If there are no upcoming events: The system displays a message indicating either an empty list or a message that there are no upcoming events to display. 

_**Post Conditions:**_ 

* The user successfully views the details of the event.
* The user has the option to participate in the event if interested.
* The user can navigate back to the list of upcoming events or other sections of the website.
* If there are no upcoming events, the user is informed accordingly, either through an empty list or a message indicating the absence of upcoming events.

## View Classes 
**_Name:_** View Classes 

**_Brief Description:_** This use case involves users viewing the available classes or activities offered by the community. 

**_Actors:_** User, Database.

**_Preconditions:_** The user is on the homepage of the website. 

**_Basic Flow:_** The user selects the "Classes" tab from the navigation menu. The system displays available classes. The user may filter or search for specific classes based on category, age etc. The user identifies a class of interest and clicks on it. The system presents the details of the class: title, description, schedule instructor information, and any other relevant details. 

**_Alternate Flow:_** None.

**_Exception Flows:_** If there are no classes available: The system displays a message indicating either an empty list or a message that there are no classes available to display.

**_Post Conditions:_** 

*	The user successfully views the details of the class.
*	The user has the option to register for the class if interested.
*	The user can navigate back to the list of available classes or other sections of the website.
*	If there are no classes available, the user is informed accordingly, either through an empty list or a message indicating the absence of available classes.

## View News Updates
**_Name:_** View News Updates 

**_Brief Description:_** This use case involves users viewing the latest news updates or announcements from the community.

**_Actors:_** User, Database.

**_Preconditions:_** The user is on the homepage of the website. 

**_Basic Flow:_** The system displays a list of recent news updates or announcements. The user identifies a news update of interest. The system presents the details of the news update: title, summary, date of publication, and full content. When the date of the news and updates has passed the news and updates will be automatically removed.

**_Alternate Flow:_** None.

**_Exception Flows:_** If there are no classes available: The system displays a message indicating either an empty list or a message that there are no classes available to display. 

**_Post Conditions:_** 

*	The user successfully views the details of the selected news update.
*	The user can navigate back to the list of news updates or other sections of the website.
*	If there are no news updates available, the user is informed accordingly, either through an empty list or a message indicating the absence of news updates.
*	The database reflects any updates made to the viewed news updates or announcements.

## Manage Event
**_Name:_** Manage Event

**_Brief Description:_** This use case involves admins managing events in the community, including creating, editing, and deleting events.

**_Actors:_** Admin, Database.

**_Preconditions:_** The admin is logged into the community website. The admin is on the homepage of the website.

**_Basic Flow:_** The event manager selects the "Manage Events" section. The system displays a list of existing events. The admin chooses one of the following actions: 
Create Event: The admin clicks on the "Create Event" button. The system presents a form for entering event details. The admin fills in the event details (e.g., title, date, time, location, description). The admin submits the form. The system creates the new event and adds it to the events list. 
Edit Event: The admin selects the event they want to edit from the events list. The system presents the event details in an editable format. The admin makes the necessary changes to the event details. The admin saves the changes. The system updates the event details. Delete Event: The admin selects the event they want to delete from the events list. The admin confirms the deletion. The system removes the event from the events list. The system updates the events list accordingly.

**_Alternate Flow:_** If the admin decides to cancel the creation or editing of an event: The system cancels the operation and returns the admin to the events list.

**_Exception Flows:_** If the admin attempts to create or edit an event without filling in all the required fields and information, or if incorrect information is provided, such as an incorrect password or username, the system displays an error message prompting the admin to complete all mandatory fields correctly before proceeding. The creation or editing process is halted until all required fields are correctly filled.

**_Post Conditions:_** 

*	If a new event is created, it is successfully added to the events list in the database.
*	If an existing event is edited, the changes made by the admin are successfully updated in the event details stored in the database.
*	If an event is deleted, it is successfully removed from the events list in the database.
*	The events list in the database reflects any changes made during the management of events.
*	If the admin cancels the creation or editing of an event, no changes are made to the events list.
*	If the admin does not have permission to manage events, no changes are made to the events list, and an error message is displayed indicating the lack of permission.

## Manage Classes
**_Name:_** Manage Classes

**_Brief Description:_** This use case involves admins managing classes or activities in the community, including creating, editing, and deleting classes.

**_Actors:_**  Admin, Database.

**_Preconditions:_** The admin is logged into the community website. The admin is on the homepage of the website.

**_Basic Flow:_** The admin selects the "Manage Classes". The system displays a list of existing classes or activities. The admin chooses one of the following actions:
Create Class: The admin clicks on the "Create Class" or "Add Activity" button.
The system presents a form for entering class details.
The admin fills in the class details (e.g., title, category, date, time, location, instructor, description). The admin submits the form. The system creates the new class or activity and adds it to the list.
Edit Class: The admin selects the class they want to edit from the list. The system presents the class details in an editable format. The admin makes the necessary changes to the class details. The admin saves the changes. The system updates the class details.
Delete Class: The admin selects the class they want to delete from the list. The admin confirms the deletion. The system removes the class from the list. The system updates the classes list accordingly.

**_Alternate Flow:_** If the admin decides to cancel the creation or editing of a class:
The system cancels the operation and returns the admin to the classes list.

**_Exception Flows:_** If the admin attempts to create or edit a class without filling in all the required fields and information, or if incorrect information is provided, such as an incorrect password or username, the system displays an error message prompting the admin to complete all mandatory fields correctly before proceeding. The creation or editing process is halted until all required fields are correctly filled.

**_Post Conditions:_**

*	If a new class is created, it is successfully added to the classes list in the database.
*	If an existing class is edited, the changes made by the admin are successfully updated in the class details stored in the database.
*	If a class is deleted, it is successfully removed from the classes list in the database.
*	The classes list in the database reflects any changes made during the management of classes.
*	If the admin cancels the creation or editing of a class, no changes are made to the classes list.
*	If the admin does not have permission to manage classes, no changes are made to the classes list, and an error message is displayed indicating the lack of permission.

## Manage News and Updates
**_Name:_** Manage News and Updates

**_Brief Description:_** This use case involves admins managing news, updates or announcements in the community, including creating, editing, and deleting updates.

**_Actors:_**  Admin, Database.

**_Preconditions:_** The admin is logged into the community website. The admin is on the homepage of the website.

**_Basic Flow:_** The admin selects the "Manage Updates". The system displays a list of existing updates or announcements. The admin chooses one of the following actions:
Create Update: The admin clicks on the "Create Update" or "Add Announcement" button. The system presents a form for entering updated details. The admin fills in the update details (e.g., title, content, date, category). The admin submits the form. The system creates a new update or announcement and adds it to the list.
Edit Update: The admin selects the update they want to edit from the list. The system presents the updated details in an editable format. The admin makes the necessary changes to the update details. The admin saves the changes. The system updates the update details.
Delete Update: The admin selects the update they want to delete from the list. The admin confirms the deletion. The system removes the update from the list. The system updates the updates list accordingly.

**_Alternate Flow:_** If the admin decides to cancel the creation or editing of an update:
The system cancels the operation and returns the admin to the updates list.

**_Exception Flows:_** If the admin attempts to edit news and updates without filling in all the required fields and information, or if incorrect information is provided, such as an incorrect password or username, the system displays an error message prompting the admin to complete all mandatory fields correctly before proceeding. The creation or editing process is halted until all required fields are correctly filled.

**_Post Conditions:_** 

*	If a new update is created, it is successfully added to the updates list in the database.
*	If an existing update is edited, the changes made by the admin are successfully updated in the update details stored in the database.
*	If an update is deleted, it is successfully removed from the updates list in the database.
*	The updates list in the database reflects any changes made during the management of updates.
*	If the admin cancels the creation or editing of an update, no changes are made to the updates list.

## Login 
**_Name:_** Login

**_Brief Description:_** This use case involves the admin logging into the community website to access administrative functionalities.

**_Actors:_** Admin, Database.

**_Preconditions:_** The admin has valid credentials (username and password) for the community website.

**_Basic Flow:_** The admin navigates to the login page of the community website.
The admin enters their username and password into the respective fields.
The admin submits the login form.
The system verifies the admin's credentials against the database.
If the credentials are valid, the system grants access to the admin and redirects them to the homepage.
If the credentials are invalid, the system displays an error message indicating that the login attempt failed.

**_Alternate Flow:_**  None.

**_Exception Flows:_** If the admin enters an incorrect username or password, the system displays an error message and prompts the admin to try again.
If there is an issue with the database or server connectivity during the login process, the system displays an error message indicating a technical problem and advises the admin to try again later.

**_Post Conditions:_** 

*	If the login is successful, the admin gains access to administrative functionalities.
*	If the login fails, the admin remains on the login page and is prompted to try again.

## Sign up for Class
**_Name:_** Sign up for Class

**_Brief Description:_** This use case allows users to register for available community classes via an external registration website

**_Actors:_** User, External Database.

**_Preconditions:_** The user is on the homepage of the website.

**_Basic Flow:_** The user selects the "Classes" tab from the navigation menu. The system retrieves and displays a list of available classes. The user may filter or search for specific classes based on category, age, etc. The user identifies a class of interest and clicks on it. The system presents the class details, including the title, description, schedules, instructor information, and any other relevant details. The user clicks on the registration link provided in the class details. The system redirects the user to the external registration website.

**_Alternate Flow:_**  None.

**_Exception Flows:_**  In case of any error after clicking on the link, an error message will be displayed for which the server or browser is responsible.

**_Post Conditions:_** 

*	The user is redirected to the external registration website.
*.      The user has the option to register for the selected event on the external site.

## Sign up for Event
**_Name:_** Sign up for Event

**_Brief Description:_** This use case allows users to register for upcoming community events via an external registration website.

**_Actors:_** User, External Database.

**_Preconditions:_** The user is on the homepage of the website.

**_Basic Flow:_** The user enters the website or selects the "Events" tab from the navigation menu. The system retrieves and displays a list of upcoming events, sorted by date.
The user identifies an event of interest and clicks on it. The system presents the event details, including the title, description, date and time, location, and any accompanying media (image or video). The user clicks on the registration link provided in the event details. The system redirects the user to the external registration website.

**_Alternate Flow:_**  None.

**_Exception Flows:_**  In case of any error after clicking on the link, an error message will be displayed for which the server or browser is responsible.

**_Post Conditions:_** 

*	The user is redirected to the external registration website.
*.      The user has the option to register for the selected event on the external site.


