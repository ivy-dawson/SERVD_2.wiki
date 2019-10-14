# Stage 2
## **Project Name**
SERVD
## **Problem Description**
There doesn't currently exist an efficient method for volunteer organizations to both create events and allow for volunteers to sign up for an event. The SERVD website aims to solve this problem but it is currently only a basic framework and doesn't have features necessary for use and is also not currently live for use.

## Objectives
1. Implement sign up feature for students/create event feature for organizers
2. Allow organization to view roster of who has signed up for an event
3. Implement about me/contact page for organizations
4. Add student profile tab with history of events and personal information
5. Option to “favorite” an organization, then have automatic emails sent out about upcoming events 
6. Have a “Previous Events” list for events of each organization that have already happened
7. Functional built-in calendar to keep track of events you signed up for 
8. Tags for Organizations and events
9. Comment section for each event 

## How each objective addresses the problem
1. This feature would allow for the events that the website is based off of to be posted and signed up for by various volunteers
2. Organizations can get a headcount of who is attending and possibly reach out to those participants
3. Allows students or volunteers to learn more about a specific organization and contact them if necessary
4. This will let students/volunteers view what events they’ve attended, how many hours they’ve volunteered, and edit any personal information when necessary
5. This will allow students/volunteers to hear about upcoming events from their favorite organizations; they will also have the option to be notified 7 days, 3 days, 1 day, etc. in advance 
6. Show students/volunteers what events have happened and what they missed out on(incentive to sign up earlier)
7. Shows clearly what events are occurring on what days and if there is overlap between events
8. Allow students/volunteers to seek out related organizations/events based on their tags
9. Allow students/volunteers to ask organization appropriate questions about the logistics of the event

## Non Functional Objectives
1. Aesthetic of the website
2. Increased security/privacy
3. Compliance with ADA and other laws/regulations
4. Speed/efficiency of the website. 


## Diagram
![](https://github.com/Brian-Dawson/SERVD_2/blob/master/docs/Proto%20Diagram.png)

# Stage 3
Elaboration: Requirements, Modeling & Analysis

## Description of Project
 As a group, we will add on multiple useful features to the SERVD software website. Specifically, we will be implementing the features associated with events. Some modules of functionality that are top priority are creating, editing, and canceling events, uploading possible waiver forms, giving feedback on an event, and allowing organizations to see a roster of their event. Some stretch goals of ours is to make an “about me” page for each organization so people can learn more about their cause, and to implement a chat feature between volunteers and the organization but that will require much more security. 
Raj: “This sounds great. In terms of creating events, is there a way for an organization to easily schedule recurring events (ie. volunteer activity happens every 2nd and 4th Wednesday)? Although the chat feature sounds interesting, I think that organizations would prefer that volunteers email them directly with their questions, so that all communication is streamlined.”

## Discussion of Issues Addressed
The issues we are addressing are that we are allowing people to find more opportunities to volunteer in their local communities as well as making organizations visible to those who may not be aware of their presence in the community. The functionality that we will be adding into SERVD will provide better communication between the organizations and volunteers and allows them to sign up for events for free (making it more cost effective for all parties involved). 
Raj: ”Absolutely - the ability for volunteers to sign up and organizations to know who has signed up would be incredibly helpful.”

## Legal Issues
We do not believe there will be too many legal issues within the SERVD software. If there ever comes a feature where organizers or volunteers of the organization can communicate with students/volunteers of a specific event, there is a possibility of inappropriate and/or malicious messages. Maybe the legality or validity of various non-profit organizations can come into play. Another consideration is injuries or problems that occur while a user is volunteering, but the liability in that situation would be placed on the organization, not the software. 
Raj: ”Another reason why I prefer organizations and volunteers to communicate via email rather than through SERVD itself. I agree that incidents that occur in-person is between the organization and the volunteer.”

## Use Case Diagram: 
![](https://github.com/Brian-Dawson/SERVD_2/blob/master/docs/Use%20Case%20ServD%20CELR.png)

# Use Case Descriptions
 
## Use Case
View roster of an event
### Purpose
The organization should be able to view the names of the volunteers who have signed up for a specific event. 
### Preconditions
The roster has a maximum number of volunteers that are in the list (does not go above the max), the event in question is one in which the organization is hosting and not another one’s, Event has been created and is in the calendar
### Actors
Organizations, Student/Volunteer
### Scenario
The organization logs onto the website and enters their usernames and password
They go to the calendar and click on their event
They click on the “view roster” button on the page with all the other information
The roster of that event is shown, showing the names of the students who have signed up (first & last name)
### Exceptions
The roster is empty
The software displays a message like “This event’s roster is empty”
The roster has two students with the same exact full name
Use the students TCNJ ID to differentiate them
### Open Issues
How long are these rosters stored in the system?

## Use Case
Create and edit events for the calendar
### Purpose
The organization wants to provide easy access to information about the event and allow for students to easily see the event within the context of other events and within a calendar. 
### Preconditions
The event must include all necessary information such as the date, time, location, size, and host organization. All of these must be accurate so the volunteers are given the correct information. Event must take place after the current date.   
### Actors
Organizations, Student/Volunteer
### Scenario:
The organization logs onto the website and enters their usernames and password
They go to the calendar and click on the add event button
They input the correct information with regards to the date, time, location, size of event, etc.
They click on “ok” and then the event is put into the calendar
If the organization needs to, they can click on their event in a list and edit the information if they need to, finishing their changed by clicking “submit”
### Exceptions
The organization enters the date or time wrong
Organization is able to edit their events in the calendar
The organization is already having an event at the same time
Check the event’s time and location against other events that are happening and correct the user accordingly
### Open Issues
How to solve time conflicts with events within the organization and in the overall website

## Use Case
Delete event from the calendar
### Purpose
The organization wants to delete an event 
### Preconditions
The event must be created and be in the calendar and cannot have happened yet.  
### Actors
Organizations, Student/Volunteer
### Scenario
The organization logs in to the system with the username and password
They go to the calendar and click on the event to delete in the calendar
On the page with all of the information, the organization has to click on the “Delete Event” button
The organization confirms the deletion of the event
The event disappears from the calendar for good
### Exceptions
The event to be deleted has happened already
These events will be archived and will not appear in the calendar after they have occured, so this function will not worry about these events
### Open Issues
How to contact the volunteers about the deletion of an event, the minimum amount of time required before an event will not be allowed to be deleted (i.e. an event cannot be deleted the day before it happens → too short of notice for students)


## Use Case
Categorize Events (tags)
### Purpose
The organization can tag its events with keywords that users or volunteers can use to help filter their results when they search for an event
### Preconditions
The event is created and has tags that are chosen from a list of words
### Actors
Organizations, Student/Volunteer
### Scenario
The organization logs onto the website and enters their usernames and password
In the middle of creating the event, the organization can select from a list of keywords, any associated tags that they would like the event
The organization can edit these tags, removing and adding new ones
### Exceptions
The organization decides to add no tags to the event
This is allowed, although we feel like this is not recommended since it will be filtered out of results
### Open Issues
What are the tags that are going to be included in the list? → examples of events?

## Use Case
Upload Waiver
### Purpose
The organization can upload a waiver for a specific event and then allow volunteers to download the waiver.
### Preconditions
The event is created and the waiver already exists. 
### Actors
Organizations, Student/Volunteer
### Scenario
The organization logs onto the website and enters their usernames and password
The organization goes to the event page and selects the upload waiver. 
The waiver is uploaded and then checked to see if the file format is correct.
### Exceptions
The waiver isn’t in the correct file structure
The website will tell the organization that the waiver isn’t in the correct file structure and ask them to re-upload the correct file.
### Open Issues
What file formats should be allowed? 

## Analysis Class Diagram
![](https://github.com/Brian-Dawson/SERVD_2/blob/master/docs/Stage%20III%20Class%20Diagram.png)

## Security Requirements and Features
Keep the information/profile of students and volunteers separate and private from other students, volunteers and the organization of a specific event. 
Possibly validate/background check organizations that wish to be included on the platform.
Raj: ”In terms of the validity of the organizations, if we are able to have an admin-level access account that can verify organizations, then I am hoping that we can act as the approvers. Only the admin should be able to see profiles of volunteers/students (if anyone).”

## Backup and Recovery Requirements & Implementation
Backup of all students/volunteers/organizations data, information, history, etc. Keep track of list of events, past and upcoming, and it’s attributes in a database. 
Raj: ”Yes, a record of past events and other information would be greatly appreciated as we can track activity and report on it.” 


