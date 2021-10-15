**Name:** Main Activity

**Responsibilities:**
- is the initial UI with tabs on the bottom for today's habit schedule, event list, habit list, and community list
- also allows for notifications and searching for habits

**Collaborators:**
- Today Activity; shows tab for navigating to the today activity
- Event Activity; shows tab for navigating to the event activity
- Habit Activity; shows tab for navigating to the habit activity
- Community Activity; shows tab for navigating to the community activity

***

**Name:** Habit

**Responsibilities:** 
- holds a title/name
- holds a reason for the habit
- holds the date for the habit to start
- also holds a schedule for what days of the week the habit should occur

**Collaborators:**
- HabitListAdapter; for being able to populate a listview of all habits
- Add, View, Edit habit activities; requires the Habit object to modify its information
- Add/view habit event activity; requires a habit so that it can be attached to an event
- User; a user will have certain habits and will be attached to their user profile

***

**Name:** HabitListAdapter

**Responsibilities:**
- allows the Habit class to be populated into a ListView

**Collaborators:**
- Habit
- Habit Activity; the listview adapting this class lives on the habit activity

***

**Name:** Habit Activity

**Responsibilities:**
- holds all activites and they are viewable
- allows for the addition of habit events, view, edit, and delete habits on interface

**Collaborators:**
- Habit and HabitListAdapter; will allow for the selection of habits on the listview
- HabitEvent; allows a connection to events for habits to be attached/create a new event from

***

**Name:** Event Activity

**Responsibilities:**
- holds a list of all HabitEvents objects
- allows for the selection and subsequent modification of HabitEvents on the list
- allows for creation of more HabitEvents

**Collaborators:**
- HabitEventListAdapter; shows the list of HabitEvents on the list
- HabitEvent; shows the objects and partial information on this activity page

***

**Name:** Community Activity

**Responsibilities:**
- Holds a listview of all users using the app
- allows for current user to follow another user's habits

**Collaborators:**
- User and UserListAdapter; for viewing and being able to select certain users on the list and also the ability to follow their habits

***

**Name:** User Notification Fragment Activity

**Responsibilities:**
- Shows the current user the other users that want to follow their habits
- allows for the current user to let others be able to follow their habits or decline

**Collaborators:**
- User; is required for showing which users are wanting to follow

***

**Name:** HabitEvent

**Responsibilities:**
- holds a title for the event
- holds a habit object
- holds an optional comment
- allows for an optional photograph for recording what happened
- also has an optional location for where the HabitEvent occured

**Collaborators:** 
- HabitEventListAdapter; allows the HabitEvent to be viewed as a listview
- Habit; allows for the HabitEvent to be 'linked' to an existing habit for the 

***

**Name:** HabitEventListAdapter

**Responsibilities:**
- for implementing the methods so that HabitEvents can be viewed as a ListView on the Event Activity

**Collaborators:**
- HabitEvent; the object that we're using to create our adapter
- Event Activity; the page that shows all HabitEvents

***

**Name:** Add Habit Activity

**Responsibilities:**
- To add the habit
- To add the reason for the joke
- To add the start date of the habit 

**Collaborators:**
- Habit; creates a new instance of a habit
- HabitListAdapter; adds the habit to this adapter so it can show up on the ListView
- Habit Activity; the parent page activity

***

**Name:** View Habit Activity

**Responsibilities:**
- To view details of the habit such as its title and reason
- There is also an indicator that we're able to view days we did the habit and days we did not

**Collaborators:**
- Habit
- HabitListAdapter
- Habit Activity; the parent page activity

***

**Name:** Edit Habit Activity

**Responsibilities:**
- To edit the habit
- To edit the reason for the joke
- To edit the start date of the habit 

**Collaborators:**
- HabitListAdapter
- Habit Activity; the parent page activity

***

**Name:** Add Habit Event Activity

**Responsibilities:**
- Links a habit to the habit event
- Has option to attach a location to the event
- Has option to attach/take a picture for the event

**Collaborators:**
- HabitEvent
- HabitEventListAdapter
- Habit Event Activity

***

**Name:** Find User Activity

**Responsibilities:**
- Allows the search for other users using the application
- Has a way to search for users in the list
- Has a way for you to request to follow a user's habits

**Collaborators:**
- User
- UserListAdapter

***

**Name:** User

**Responsibilities:**
- Essentially an interface for requesting to following other user's habits
- contains information about a user's habits

**Collaborators:**
- Habit
- Find User Activity
- UserListAdapter

***

**Name:** UserListAdapter

**Responsibilities:**
- Allows for Users to be seen in a ListView of the Find User Activity

**Collaborators:**
- User
- Find User Activity