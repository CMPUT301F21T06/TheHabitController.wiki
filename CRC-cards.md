| Main Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Initial UI that navigates to habit schedule, event list, habit list, and community list|Today Fragment Activity; shows tab for navigating to the today activity|
|Allows for notifications about habit followers|Event Fragment Activity; shows tab for navigating to the event activity|
|Handles the login page and logic for users|Habit Fragment Activity; shows tab for navigating to the habit activity|
|Allows the store of the current user|Community Activity; shows tab for navigating to the community activity|
||User class; stores the current user's information and there is a way to retrieve it for other activity fragments|

| Habit ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Holds a title/name|HabitListAdapter; for being able to populate a listview of all habits|
|Holds a reason for the habit|EditHabitFragmentActivity; allows for deletion and editing of Habits in the list|
|Holds the date for the habit to start|HabitListAdapter; is used for rendering the habit's title in the list|
|Holds a schedule for what days of the week the habit should occur|HabitEvents; is associated/linked with an event on the events list|
||User; a user will have certain habits and will be attached to their user profile|

| HabitListAdapter ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Allows the Habit class' title to be rendered into a ListView|Habit class itself|
||HabitsFragmentActivity; the fragment that the Habits listview exists on|

| Habit Fragment Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Holds all habits in a list, showing their title||
|Allows for the options to view a habit (to edit or delete), or add a habit|Habit and HabitListAdapter; will allow for the selection of habits on the listview|
||allows a connection to events for habits to be attached/create a new event from|

| Event Fragment Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|holds a list of all HabitEvents objects|HabitEventListAdapter; shows the list of HabitEvents on the list|
|allows for the selection and subsequent modification of HabitEvents on the list||
|allows for creation of more HabitEvents|HabitEvent; shows the objects and partial information on this activity page|

| Community Fragment Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Holds a listview of all users using the app|User and UserListAdapter; for viewing and being able to select certain users on the list and also the ability to follow their habits|
|allows for current user to follow another user's habits||

| User Notification Fragment Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Shows the current user the other users that want to follow their habits|User; is required for showing which users are wanting to follow|
|allows for the current user to let others be able to follow their public habits or decline|Main Activity; notifications will be handled by this activity|

| HabitEvent ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|holds a title for the event|HabitEventListAdapter; allows the HabitEvent to be viewed as a listview|
|holds a habit object|Habit; allows for the HabitEvent to be 'linked' to an existing habit for the event|
|holds an optional comment||
|allows for an optional photograph for recording what happened||
|also has an optional location for where the HabitEvent occured||

| HabitEventListAdapter ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|for implementing the methods so that HabitEvents can be viewed as a ListView on the Event Activity|HabitEvent; the object that we're using to create our adapter|
||Event Activity; the page that shows all HabitEvents|

| Add Habit Fragment Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|To add the habit to the habit list|Habit; creates a new instance of a habit|
|To add the reason for the joke|adds the habit to this adapter so it can show up on the ListView|
|To add the start date of the habit |Habit Fragment Activity; the parent page activity|
|Denote public habits||

| Edit Habit Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|To view details of the habit such as its title and reason|Habit|
|There is also an indicator that we're able to view days we did the habit and days we did not|HabitListAdapter|
|To edit the habit and its fields|Habit Activity; the parent page activity|
|Also allows for deletion of the habit from our list||

| Add Habit Event Fragment Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Links a habit to the habit event|HabitEvent|
|Has option to attach a location to the event|HabitEventListAdapter|
|Has option to attach/take a picture for the event|Habit Event Activity|

| Find User Activity ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Allows the search for other users using the application|User|
|Has a way to search for users in the list|UserListAdapter|
|Has a way for you to request to follow a user's habits||

| User ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Holds user's name, email, and id|Habit|
||Find User Activity|
||UserListAdapter|
||MainActivity|

| UserListAdapter ||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Allows for Users to be seen in a ListView of the Find User Activity|User|
||Find User Activity|

|DatePicker||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|For usage in order to show the calendar fragment for selecting dates|Add and Edit Habit Fragment Activity|
||Add and Edit Habit Event Fragment Activity|

|UserToHabitsController||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Controller class for assigning habits to a user or the current user on the application|User class|
|Has functionalities to also update the Firestore DB|Habits class|

|HabitEventsToHabitsController||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Controller class for handling assigning habits to habit events |Habits class|
|There is Firebase functionalities|Habit Events class|
|Also requires functionality to handle deletion of habits to propogate to deletion of associated habit events||

|UserFollowUserController||
| --- | --- |
|**Responsibilities**|**Collaborators**|
|Allows the following of a user to another user on the community page|User Notification Fragment Activity|
|Will only allow for the following of Users public habits|Habits class|
|Must coordinate with notifications to allow users to allow the follow|User class|

