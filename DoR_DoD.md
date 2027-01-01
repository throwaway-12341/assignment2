# assignment2

## role and responsibility of stakeholders
| sr. | role | responsibility |
|:--- | :---: | ---: | 
| 1 | student | uses the system to view and participate in events | 
| 2 | admin | manages events and handles student participation aprovals |
| 3 | faculty coordinator | monitors student participation in activities |
| 4 | system tester | tests and validates the functionality of the system | 
| 5 | management | reviews event and student particicpation reports |

## user stories

**us-1: student registration**
as a student, i want to register on the system so that i can participate in activities.

**us-2: student login**
as a student, i want to log in securely so that my data remains protected

**us-3: view events**
as a student, i want to view upcoming events so that i can choose events of interest

**us-4: event registration**
as a student, i want to register for an event so that my participation is recorded

**us-5: add events**
as an admin, i want to add new events so that students can participate

**us-6: approve participation**
as an admin, i want to approve student participation so that events are properly managed

**us-7: participation reports**
as a faculty coordinator, i want to view participation reports so that i can track student involvement

**us-8: manage events**
as an admin, i want to update or delete event details so that event information remains accurate


## Acceptance criteria

###us-1: student registration 
- **given**: the student is on the registration page
- **when**: valid details are entered
- **then**: the system should create a new student account

###us-2: student login
- **given**: the student has a registered account
- **when**: correct credentials are entered
- **then**: the student should be logged in successfully

###us-3: view events
- **given**: the student is logged in
- **when**: the events page is opened
- **then**: a list of upcoming events should be displayed

###us-4: event registration
- **given**: the student is logged in 
- **when**: the student clicks on register for an event
- **then**: the participation should be confirmed

###us-5: add event
- **given**: the admin is logged in
- **when**: event details are submitted
- **then**: the event should be added to the system

###us-6: approve participation
- **given**: a student has registered for an event
- **when**: the admin approves the request
- **then**: the student status should change to approved
