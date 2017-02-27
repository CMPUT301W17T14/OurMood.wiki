# User cases:
# Use case 1

	|Use case name|	View following participants' mood events|
	|Participating Actors|Participant|
	|Goal|View following participant mood events|
	|Trigger|After logging successfully|
	|Precondition|User have a unique account|
	|Post-condition|Following participants' mood events displayed|

	|Base Flow|1. System display all following participants' mood events.|

# Use case 2

	use case name: 		View detail of a particular mood event
	Participating Actors:	Participant
	Goal:			View detail of a particular mood event
	Trigger:		Click on a particular mood
	Precondition:		User is viewing following participants' mood 
	Post-condition:		Display detail of mood

	Base Flow:
		1. user click on a particular mood event on the viewing page
		2. system display the detail.

#Use case 3 Mood Events Map 
        Use Case Name: Mood Events Map
        Participating Actors: participant
        Goal: participant can see other people emotional states and user name in map
        Trigger: participant chooses the map bottom
        Precondition: provide filtered mood following list
        Postcondition: On success, see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations).

        Base Flow:
		1. user click on back return to last activity


#Use case 4 Select Your Location
Use Case Name: Select Your Location
 
Participating Actors: participant
 
Goal: participant can see own location and select a location
 
Trigger: participant chooses the map bottom
 
Precondition: provide a location
 
Postcondition: On success, can provide a location for a new mood event.

Base Flow:
                1. user click on select this location return a position data
		2. user click on back return to last activity


#Use case 5 My Mood Events Map

Use Case Name: My Mood Events Map
 
Participating Actors: participant
 
Goal: participant can see own emotional states in map
 
Trigger: participant chooses the "concert to map" bottom
 
Precondition: provide participant's filtered mood events list
 
Postcondition: On success, see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations).

Base Flow:
		1. user click on back return to last activity

#Use case 6 Mood Events Nearby

Use Case Name: Mood Events Nearby
 
Participating Actors: participant
 
Goal: participant can see own mood states in map
 
Trigger: participant chooses the nearby bottom
 
Precondition: provide participant's current location
 
Postcondition: On success, see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location.

Base Flow:
		1. user click on back return to last activity

# Use Case 7 Add mood event

Participating Actors: User
Goal: User adds a new mood event to the mood history.
Trigger: User chooses the Add option
Precondition: User want to add his/her moods
Postcondition:
On success,1)The new moods event uploads to the server
           2)
           3)Other user who follows can see this mood event.
Basic Flow:
  1. User chooses an emotional states.
  2. User submits an optional trigger.
  3. User submits an optional social situation.
  4 . User chooses Reason option.
  5. User submits a brief textual explanation (no more than 20 characters or 3words).
  6. User submits a photograph.


# Use Case 8: Profile

Participating Actors: User
Goal: User can view, edit and search mood history, and add new mood event
Trigger: User chooses the profile option.
Precondition: User wants to view/search/edit his/her moods.
Postcondition:
1)	User want to add a new mood:
On success, user jump to AddMoodEvent.
2)	User wants to search mood history:
On success, user can get the right mood event.
3)	User wants to edit mood history:
On success, the mood event is edited.
Basic Flow:
1.	User click add new mood button, jump to AddMoodEvent.
2.	User search for mood/state/text, show the right mood event.
3.	User click on the list of mood history, mood is edited.


# Use Case 9: Search New Friends

Participating Actors: User
Goal: User want to follow a new friend.
Trigger: User chooses the  SearchNewFriends option
Precondition: User want to follow a new friend
Postcondition:
On success, the other user will get a invitation.
Basic Flow:
1.	User search for a friend
2.	User click add new friend button.


# Use Case 10:  New Follower

Participating Actors: User
Goal: User want to accept an invitation
Trigger:  User receive a invitation.
Precondition: User want to add a new friend
Postcondition:
On success, the user is followed.
Basic Flow:
1.	User click accept button.


case 1:

| Name | Sign up |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to create account  |
| Trigger | Click the button to allow user to create account |
| Pre-condition | User should have a unique name  |
| Post-condition | User account created |
| Basic Flow | 1. User enters unique username  \2. User clicks signup button\3. User enter in the Home page  |
| Exceptions | account name is occupied by other person |
| Related Version | US 03.01.01 |

 case:2

| Name | Sign in |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to log in account  |
| Trigger | Click the button to allow user to log in account |
| Pre-condition | User should have validated account  |
| Post-condition | User can enter the app from Home page |
| Basic Flow | 1. User enters username \2. User enters the Home page  |
| Exceptions | user name is invalided |
| Related Version | US 03.01.01 |

case: 3

| Name | Sign Out |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to log out account  |
| Trigger | Click the button to allow user to log out account |
| Pre-condition | User should have validated account and User must have logged in the account  |
| Post-condition | User can sign out the app from app |
| Basic Flow | 1. User enters username / 2. user click the sign out button /2. User enters to the Home page|
| Exceptions | no internet connection |
| Related Version | US 03.01.01 |

case 4:

| Name | View following participants' mood events |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to view been followed users' mood events  |
| Trigger | touch the screen to display the moods |
| Pre-condition | 1.User should have validated account 2.User must have logged in the account 3.User must follow other users |
| Post-condition | User can view all other followers' mood |
| Basic Flow | 1. User touch the screen / 2. user view the other users' moods |
| Exceptions | Internet connection error |
| Related Version | US 01.02.01 |

case 5:

| Name | detail of a particular mood event |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to View detail of a particular mood event  |
| Trigger | touch the specific mood on screen |
| Pre-condition | 1.User should have validated account 2.User must have logged in the account 3.User must follow other users 4. Other users must post their own moods |
| Post-condition | User can view the detail of other followers' mood |
| Basic Flow | 1. User choose the specific mood / 2. user clicks the specific mood on screen |
| Exceptions | Internet connection error |
| Related Version | US 01.03.01 |

case 6:

| Name | Mood Events Map |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see other people emotional states and user name in map  |
| Trigger | click the "convert to map" button |
| Pre-condition | 1.User should have validated account 2.User must have logged in the account 3.User must follow other users 4. Other users must post their own moods |
| Post-condition | User can view other followers' mood on map |
| Basic Flow | 1. User choose the specific mood / 2. user clicks the specific mood on screen 3. user clicks the "convert yo map" button to see other users' moods on map. |
| Exceptions | Internet connection error |
| Related Version | US 06.04.01 |








case 7:

| Name | Mood Events Nearby |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see other people emotional states near by |
| Trigger | click the "near by" button |
| Pre-condition | 1.User should have validated account 2.User must have logged in the account 3. Other users must post their own moods |
| Post-condition | User can view other followers' mood within 5 km of user's current location |
| Basic Flow | 1.  user clicks the "near by" button /2. user see other users' moods near by. |
| Exceptions | Internet connection error |
| Related Version | US 06.03.01 |


case 8:

| Name | Select Your Location |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see own location and select the correct location |
| Trigger | choose adding location when post new mood |
| Pre-condition | 1.User should post new mood/ 2.User must have logged in the account /3. user should choose add location |
| Post-condition | User post mood with own location |
| Basic Flow | 1.  user is on the process of posting mood /2. user click the location button to get a position data /3. user add the location data on the mood /4. user post the mood with location |
| Exceptions | map app cannot be used|
| Related Version | US 06.01.01 |




case 9:

| Name | My Mood Events Map |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see see own emotional states in map |
| Trigger | click "convert to map" bottom in profile page|
| Pre-condition | 1.User should post mood before / 2.User must have logged in the account /3. user should be in profile page  |
| Post-condition | User view own moods on map |
| Basic Flow | 1.  user click the profile button and enter profile page /2. user click the "convert to map" button. /3. user view own moods on map |
| Exceptions | map app cannot be used, internet connection error|
| Related Version | US 06.02.01 |









Use Case 10: Add Mood Event

|Name | Add Mood Event |
| --- | --- |
|Primary Actor | User |
|Goal |Allow user to start creating a new mood|
|Trigger | Click on the Add Mood button|
|Pre-condition | User successfully login |
|Post-condition| New mood event shows up on the top of the moods' list|
| Basic Flow | 1. User presses "Add Mood" button 2. User is taken to the add mood event 3. User selects mood drop-down and picks preselected moods 4. User selects Trigger textView and enters their text 5. User selects social situation drop-down and selects preselected situations 6. User chooses to enter picture for their mood 7. User chooses to add their current location 8. User presses checkmark at top of page 9. App takes user back to homepage|
| Exceptions |	Internet connection error|
|Related Use Cases | US 05.01.01|



Use Case 11: Search New Friends

| Name | Search New Friends |
| --- | --- |
| Primary Actor | User |
| Goal | User can send follow request to other users |
| Trigger | Click Add New Friend button |
| Pre-condition | User chooses the SearchNewFriends option  |
| Post-condition | Request sent to selected user. On success, the other user will get a invitation |
| Basic Flow | 	1. User search for a friend 2. User click add new friend button 3. If accept, user can receives followed user's mood events |
| Exceptions | Internet connection error |
| Related Use Case | 05.03.01 |



Use Case 12: New Follower

| Name | New Follower |
| --- | --- |
| Primary Actor | User |
| Goal | User can accept an request from other users  |
| Trigger | Click accept button |
| Pre-condition | receive request from other user  |
| Post-condition | User accept the other to follow |
| Basic Flow | 	1. Another user requests to follow 2. After accepting, can back to main page |
| Exceptions | Internet connection error |
| Related Use Case | 05.04.01 |


Use Case 13: Filter Mood History

| Name | Filter Mood History |
| --- | --- |
| Primary Actor | User |
| Goal | User can filter mood history  |
| Trigger | Click filter button |
| Pre-condition | User successfully login |
| Post-condition | Shows filtered results |
| Basic Flow | 1. User click filter button 2. Shows a list order by different filter methods 3. User can click one of mood event to see details |
| Exceptions | Internet connection error |
| US covering | 04.02.01, 04.03.01, 04.04.01|


+Use Case 14: Add Mood Event
 
+|Name | Add Mood Event |
+| --- | --- |
+|Primary Actor | User |
+|Goal | user can add a new mood|
+|Trigger | Click on the Add Mood Event button|
+|Pre-condition | User login |
+|Post-condition| New mood event add to the mood event list|
+| Basic Flow | 1. User click Add Mood Event button 2. User is taken to the add mood event 3. User selects mood 4. User selects Trigger textView and enters their text 5. User selects social situation 6. User chooses picture for mood 7. User can add their current location 8. user can back to homepage|
+| Exceptions |	Internet connection error|
+|Related Use Cases | 01.05.01 |
 
+Use Case 15: Edit Mood Event
 
+|Name | Edit Mood Event |
+| --- | --- |
+|Primary Actor | User |
+|Goal | user can edit a mood event |
+|Trigger | Click on one of mood event in the list|
+|Pre-condition | User login |
+|Post-condition| Save edited mood event|
+| Basic Flow | 1. User click one of mood event in the list 2. User can edit mood event for mood, Trigger, social situation, picture, location 3. user can click save button and then back |
+| Exceptions |	Internet connection error|
+|Related Use Cases | 01.06.01 |






















