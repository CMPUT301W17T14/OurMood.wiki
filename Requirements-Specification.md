Use Cases

case 1: Sign Up

| Name | Sign up |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant  to create account  |
| Trigger | Click the button to allow participant to create account |
| Pre-condition | Participant should have a unique name  |
| Post-condition | Participant account created |
| Basic Flow | 1. Participant  clicks on the Sign Up button |
| | 2. Participant clicks on the text View |
| | 3. Participant enters unique username |
| | 4. Participant  clicks signup button |
| | 5. If username is not occupied,  Participant enters "Sign Up Succeed" Page |
| | 6. Participant clicks "Start Surfing" button |
| | 7. Participant  enters Home page  |
| Exceptions | 1. Account name is occupied by other person |
| | 2. Account name is invalid |
| Related Requirement | US 03.01.01 |

 case 2: Sign In 
    03.01.01


| Name | Sign in |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to log in account  |
| Trigger | Click the button to allow participant to log in account |
| Pre-condition | Participant should have validated account  |
| Post-condition | Participant can enter the app from Home page |
| Basic Flow | 1. Participant clicks on the Sign In button |
| |2. Participant clicks on the text View |
| |3. Participant enters username |
| |4. Participant enters the Home page  |
| Exceptions | Account name has not been signed up |
| Related Requirement | US 03.01.01 |

case 3: Sign Out 

| Name | Sign Out |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to log out account  |
| Trigger | Click the button to allow participant to log out account |
| Pre-condition | Participant should have validated account and participant must have logged in the account  |
| Post-condition | Participant can sign out the app from app |
| Basic Flow | 1. Participant clicks the sign out button
| |2. Participant enters username 
| |3. Participant enters to the Home page|
| Exceptions | no internet connection |
| Related Requirement | US 03.01.01 |

case 4: View following participants mood events

| Name | View following participants' mood events |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to view been followed users' mood events  |
| Trigger | touch the screen to display the moods |
| Pre-condition | 1.Participant should have validated account |
| |2.Participant must have logged in the account |
| |3.Participant must follow other participant |
| Post-condition | User can view all other followers' mood |
| Basic Flow | 1. Participant click on the friends button |
| | 2. Participant view a list of his friends |
| | 3. Participant click on the name of one of his/her friend |
| | 4. Participant view a list of his/her friend's moods |
| Exceptions | Internet connection error |
| Related Requirement | US 05.03.01 |

case 5: Detail of s Particular mood event 

| Name | detail of a particular mood event |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to view detail of a particular mood event  |
| Trigger | touch the specific mood on screen |
| Pre-condition | 1.Participant should have validated account |
| | 2.Participant must have logged in the account |
| | 3.Participant must follow other Requirement |
| | 4. Other Participant must post their own moods |
| Post-condition | Participant can view the detail of other followers' mood |
| Basic Flow | 1. Participant choose the specific mood |
| | 2. Participant clicks the specific mood on screen |
| | 3. Participant can view the detail of this mood event on a new screen|
| | 4. Participant can use back button and go to menu, which allows them to click on another mood event| 
| Exceptions | Internet connection error |
| Related Requirement | US 01.04.01 |

case 6: Mood Event Map

| Name | Mood Events Map |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow Participant to see other people emotional states and Participant name in map  |
| Trigger | click the "convert to map" button |
| Pre-condition | 1.Participant should have validated account |
| | 2.Participant must have logged in the account |
| | 3.Participant must follow other Participants|
| | 4. Other Participants must post their own moods |
| Post-condition | Participant can view other followers' mood on map |
| Basic Flow | 1. Participant view a list of moods |
| |2. Participant click on earth icon on top right corner, aka convert to map|
| |3. Participant switches to screen of map which can view mood events within 5 km radius|
| |4. Participant click the convert to map icon again to go back to main page|
| | |
| Exceptions | Internet connection error |
| Related Version | US 06.04.01 |


case 7: Mood Events Nearby 

| Name | Mood Events Nearby |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow Participant to see other people emotional states near by |
| Trigger | click the "near by" button |
| Pre-condition | 1.Participant should have validated account |
| | 2.Participant must have logged in the account |
| | 3. Other Participants must post their own moods |
| Post-condition | Participant can view other followers' mood within 5 km of Participant's current location |
| Basic Flow |1.  Participant clicks the "near by" button at the bottom of the screen|
| |3. Participant is brought to another map screen 
| |2. Participant see other Participants' moods near by. |
| Exceptions | Internet connection error |
| Related Version | US 06.03.01 |


case 8: Select Your Location

| Name | Select Your Location |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow Participant to see own location and select the correct location |
| Trigger | choose adding location when post new mood |
| Pre-condition | 1.Participant should post new mood |
| | 2.Participant must have logged in the account |
| | 3. Participant should choose add location |
| Post-condition | Participant post mood with own location |
| Basic Flow | 1.  Participant is on the process of posting mood |
| | 2. Participant click the location button to get a position data |
| | 3. Participant add the location data on the mood |
| | 4. Participant post the mood with location |
| Exceptions | map app cannot be used|
| Related Version | US 06.01.01 |


case 9: My mood Events Map 

| Name | My Mood Events Map |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow Participant to see see own emotional states in map |
| Trigger | click "convert to map" bottom in profile page|
| Pre-condition | 1.Participant should post mood before |
| | 2. Participant must have logged in the account |
| | 3. Participant should be in profile page  |
| Post-condition | Participant view own moods on map |
| Basic Flow | 1.  Participant click on profile button |
| |2. Participant click on my mood event history button | 
| | 2. Participant click the "convert to map" button. |
| | 3. Participant view own moods on map |
| Exceptions | map app cannot be used, internet connection error|
| Related Version | US 06.02.01 |

Use Case 10: Add Mood Event

|Name | Add Mood Event |
| --- | --- |
|Primary Actor | Participant |
|Goal |Allow user to start creating a new mood on Profile interface|
|Trigger | Click on the Add Mood button|
|Pre-condition | User successfully login |
|Post-condition| New mood event shows up on the top of the moods' list, displaying emoji, text and location|
| Basic Flow | 1. Participant presses "Add Mood" button on Profile interface |
| |2. Participant is taken to the add mood event|
| |3. Participant selects a emotional state, which can be anger, confusion, disgust, fear, happiness, sadness, shame, surprise|
| |4. Participant selects Trigger textView and enters their text|
| |5. Participant selects social situation and enters some text|
| |6. Participant chooses to enter emoji for their mood, which have different symbols and colours.|
| |7. Participant chooses to add their current location |
| |8. Participant presses send button to post a mood event |
| |9. App takes user back to homepage|
| Exceptions |1.Internet connection error|
| |2. Mood cannot be added|
| |3.Press button without select a emotional state|
|Related Use Cases | US 01.01.01 &02.01.01 &02.02.01 &02.04.01 &01.02.01 &01.03.01 &02.03.01|


Use Case 11: Search New Friends

| Name | Search New Friends |
| --- | --- |
| Primary Actor | Participant |
| Goal | Participant can send follow request to other users |
| Trigger | Participant click Add New Friend button |
| Pre-condition | Participant chooses the SearchNewFriends option  |
| Post-condition | Request sent to selected Participant, the other Participants will get a invitation. If the selected Participant accept, participant can follow the selected Participant|
| Basic Flow |1. When press Search New Friends button, Participant can search a friend by name|
| |2. Participant click add new friend button |
| |3. If accept, Participant can receives followed user's mood events |
| Exceptions | Internet connection error |
| Related Use Case | 05.03.01 |



Use Case 12: New Follower

| Name | New Follower |
| --- | --- |
| Primary Actor | Participant |
| Goal | Participant can accept an request from other users  |
| Trigger | Click accept button |
| Pre-condition | Receive a request from other Participant |
| Post-condition | Participant accept the other to follow, then the follower can view the Participant mood event|
| Basic Flow |1. participant Click on profile button |
| |2. participant click on follower request button |
| |3. Participant can see a list of request, with the accept button beside 
| |3. Participant can click the accept button to let other participant to follow|
| |4. After accepting, follower can view Participant's mood event, Participant back to main page |
| Exceptions | Internet connection error |
| Related Use Case | US 05.02.01 |


Use Case 13: Filter Mood History

| Name | Filter Mood History |
| --- | --- |
| Primary Actor | Participant |
| Goal | User can filter mood history  |
| Trigger | Click filter button |
| Pre-condition | Participant successfully login |
| Post-condition | Shows filtered results |
| Basic Flow | 1. Participant click filter button on top left corner|
| |2. Shows a list order by different filter methods |
| |3. Participant can click on several filter options, including filtered emojis, keywords, and moods for last week.| 
| |4. Participant click on Update filter button to update the filter options| 
| |5. After filtering, the filtered moods will be displayed| 
| |6. After finish viewing, Participant can back to main interface|
| Exceptions | Internet connection error |
| US covering | 04.02.01 &04.03.01 &04.04.01|


Use Case 14: Follow other mood events 

| Name | Follow other mood events|
| --- | --- |
| Primary Actor | Participant |
| Goal | User can follow other people's most recent mood event |
| Trigger | Click mood event history button |
| Pre-condition | Participant successfully login |
| Post-condition | the user receives the approval of the following request |
| Basic Flow | 1. Participant click on start surfing button|
| |2. Shows a list order by different filter methods |
| |3. Participant can click one of mood event to see details |
| |4. Participant can ask other participants to follow their most recent mood event | 
| |5. After following, the details of that specific mood event will be displayed | 
| |6. After finish following, Participant can back to main interface |
| Exceptions | Internet connection error |
| US covering | US 05.01.01|

User case 15: Filter mood following list

| Name | Filter mood following list |
| --- | --- |
| Primary Actor | Participant |
| Goal | User can filter mood history of people followed |
| Trigger | Click update filter button after making selection in the filter menu|
| Pre-condition | Participant successfully login, and at least one follower in the following list |
| Post-condition | Shows filtered moods according to selection|
| Basic Flow | 1. Participant click on several filter options, including view last week, view event with mood, view event with keyword, and view by number of likes with the most likes coming in on the top. |
| |2. Check-mark the boxes once option is clicked on|
| |3. Keyword can be entered, but optional |
| |4. After update filter button is clicked, the result is displayed according to the filter.|
| |5. After finish following the participant can go back to the main interface, or click other buttons.|
| Exceptions | Internet connection error |
| US covering | US05.04.01, 05.05.01, 05.06.01|


Use Case 16: Edit Mood Event
 
|Name | Edit Mood Event |
| --- | --- |
|Primary Actor | participant |
|Goal | participant can edit a mood event |
|Trigger | participant Clicks on one of mood event in the list to edit mood|
|Pre-condition |  1.participant should have a active account |
| |2. participant should log in his or her account |
|Post-condition| Save edited mood event|
| Basic Flow | 1.participant log in account |
| |2. participant goes to main page |
| |3. participant clicks one of mood event in the list |
| |4. participant can edit mood event for mood, Trigger, social situation, picture, location |
| |5. participant can click save button |
| |6. Participant can view filtered 
| |7. participant goes back to main  page |
| Exceptions |	Internet connection error, Mood cannot be edited|
|Related requirement | US 01.05.01 |


Use Case 17: View Mood Event
 
|Name | View Mood Event |
| --- | --- |
|Primary Actor | participant |
|Goal | participant can view a mood event |
|Trigger | click profile button|
|Pre-condition | 1.participant should have a active account |
| |2. participant should log in his or her account |
|Post-condition| show mood event list|
| Basic Flow | 1.participant log in account |
| |2. participant goes to main page |
| |3. participant clicks profile |
| |4. participant can click one mood event to see details and back |
| |5. participant clicks back to go back to home page |
| Exceptions |	Internet connection error|
|Related requirement | 04.01.01 |


Use Case 18: Like other users mood
 
|Name | Like other users mood |
| --- | --- |
|Primary Actor | participant |
|Goal | participant tries to show own love and like to other users' moods |
|Trigger | click "like" button to show the love |
|Pre-condition | 1.participant must have logged in the account |
| |2. participant must can view other users moods |
| |3. participant should like other users' moods|
|Post-condition| user post like on other users' moods|
| Basic Flow | 1.participant log in account |
| |2. participant goes to main page |
| |3. participant will see a list of moods in the main menu |
| |4. participant clicks specific mood he or she like, revealing the details |  
| |5. participant clicks the "like" button in the mood, located at bottom right |
| Exceptions |	Internet connection error|
|Related requirement | "wow" |

Use Case 19: Offline Activities 

|Name|Offline Activities|
| --- | --- |
|Primary Actor | participant |
|Goal | participant able perform activities offline and sync once online|
|Trigger | participant device not connected to internet|
|Pre-condition | 1.participant must have logged in the account |
| |2.participant not connected online.| 
|Post-condition| user's update offline will be synced online once connection established|
| Basic Flow | 1. participant log in account |
| |2. participant goes to main page |
| |3. participant can add mood events |  
| |4. participant can edit mood events |
| |5. participant can delete mood events | 
| |6. mood events update will show up on screen while offline |
| Exceptions | Internet connection error when syncing, info cannot be updated|
|Related requirement | US 07.01.01 |

Use case 20: Delete mood event 

|Name|Delete mood event|
|---|----|
|Primary actor|Participant|
|Goal| Participant able to delete activity|
|Pre-condition|1. participant must be logged in the account|
| |2. participant already has mood events| 
|Post-condition| participant's mood event successfully deleted| 
|Basic flow|1. Participant logged into account. |
| |2. Participant click on my mood event history| 
| |3. Participant view a list of mood|
| |4. Participant click on a specific mood to see its details, with the edit button and delete button next to it|
| |5. Participant click on delete button in details | 
| |6. Participant successfully deleted mood event.| 
|Exceptions| Participant doesn't have any mood events to delete, error while deleting the mood.| 
|Related requirement | US 01.06.01|