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
|| 2. Participant clicks on the text View |
|| 3. Participant enters unique username |
|| 4. Participant  clicks signup button |
|| 5. If username is not occupied,  Participant enters "Sign Up Succeed" Page |
|| 6. Participant clicks "Start Surfing" button |
|| 7. Participant  enters Home page  |
| Exceptions | 1. Account name is occupied by other person |
|| 2. Account name is invalid |
| Related Requirement | US 03.01.01 |

 case 2: Sign In 

| Name | Sign in |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to log in account  |
| Trigger | Click the button to allow participant to log in account |
| Pre-condition | Participant should have validated account  |
| Post-condition | Participant can enter the app from Home page |
| Basic Flow | 1. Participant clicks on the Sign In button |
||2. Participant clicks on the text View |
||3. Participant enters username |
||4. Participant enters the Home page  |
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
||2. Participant enters username 
||3. Participant enters to the Home page|
| Exceptions | no internet connection |
| Related Requirement | US 03.01.01 |

case 4: View following participants mood events

| Name | View following participants' mood events |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to view been followed users' mood events  |
| Trigger | touch the screen to display the moods |
| Pre-condition | 1.Participant should have validated account |
||2.Participant must have logged in the account |
||3.Participant must follow other participant |
| Post-condition | User can view all other followers' mood |
| Basic Flow | 1. Participant click on the friends button |
|| 2. Participant view a list of his friends |
|| 3. Participant click on the name of one of his/her friend |
|| 4. Participant view a list of his/her friend's moods |
| Exceptions | Internet connection error |
| Related Requirement | US 01.02.01 |

case 5: Detail of s Particular mood event 

| Name | detail of a particular mood event |
| --- | --- |
| Primary Actor | Participant |
| Goal | Allow participant to view detail of a particular mood event  |
| Trigger | touch the specific mood on screen |
| Pre-condition | 1.Participant should have validated account |
|| 2.Participant must have logged in the account |
|| 3.Participant must follow other Requirement |
|| 4. Other Participant must post their own moods |
| Post-condition | Participant can view the detail of other followers' mood |
| Basic Flow | 1. Participant choose the specific mood |
|| 2. Participant clicks the specific mood on screen |
|| 3. Participant can view the detail of this mood event |
| Exceptions | Internet connection error |
| Related Requirement | US 01.04.01 |

case 6: Mood 

| Name | Mood Events Map |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see other people emotional states and user name in map  |
| Trigger | click the "convert to map" button |
| Pre-condition | 1.User should have validated account |
|| 2.User must have logged in the account |
||3.User must follow other users|
|| 4. Other users must post their own moods |
| Post-condition | User can view other followers' mood on map |
| Basic Flow | 1. User choose the specific mood |
||2. user clicks the specific mood on screen |
||3. user clicks the "convert yo map" button to see other users' moods on map. |
| Exceptions | Internet connection error |
| Related Version | US 06.04.01 |








case 7:

| Name | Mood Events Nearby |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see other people emotional states near by |
| Trigger | click the "near by" button |
| Pre-condition | 1.User should have validated account |
||2.User must have logged in the account |
||3. Other users must post their own moods |
| Post-condition | User can view other followers' mood within 5 km of user's current location |
| Basic Flow | 1.  user clicks the "near by" button |
||2. user see other users' moods near by. |
| Exceptions | Internet connection error |
| Related Version | US 06.03.01 |


case 8:

| Name | Select Your Location |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see own location and select the correct location |
| Trigger | choose adding location when post new mood |
| Pre-condition | 1.User should post new mood |
||2.User must have logged in the account |
||3. user should choose add location |
| Post-condition | User post mood with own location |
| Basic Flow | 1.  user is on the process of posting mood |
||2. user click the location button to get a position data |
||3. user add the location data on the mood |
||4. user post the mood with location |
| Exceptions | map app cannot be used|
| Related Version | US 06.01.01 |




case 9:

| Name | My Mood Events Map |
| --- | --- |
| Primary Actor | User |
| Goal | Allow user to see see own emotional states in map |
| Trigger | click "convert to map" bottom in profile page|
| Pre-condition | 1.User should post mood before |
|| 2.User must have logged in the account |
||3. user should be in profile page  |
| Post-condition | User view own moods on map |
| Basic Flow | 1.  user click the profile button and enter profile page |
|| 2. user click the "convert to map" button. |
|| 3. user view own moods on map |
| Exceptions | map app cannot be used, internet connection error|
| Related Version | US 06.02.01 |









Use Case 10: Add Mood Event

|Name | Add Mood Event |
| --- | --- |
|Primary Actor | Participant |
|Goal |Allow user to start creating a new mood on Profile interface|
|Trigger | Click on the Add Mood button|
|Pre-condition | User successfully login |
|Post-condition| New mood event shows up on the top of the moods' list|
| Basic Flow | 1. Participant presses "Add Mood" button on Profile interface |
||2. Participant is taken to the add mood event|
||3. Participant selects a emotional state|
||4. Participant selects Trigger textView and enters their text|
||5. Participant selects social situation and enters some text|
||6. Participant chooses to enter picture for their mood|
||7. Participant chooses to add their current location |
||8. Participant presses send button to post a mood event |
||9. App takes user back to homepage|
| Exceptions |1.Internet connection error|
||2.Press button without select a emotional state|
|Related Use Cases | US 01.01.01 &02.01.01 &02.02.01 &02.04.01|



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
| Related Use Case | 05.04.01, 05.02.01 |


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



Use Case 14: Add Mood Event
 
|Name | Add Mood Event |
| --- | --- |
|Primary Actor | Participant |
|Goal | participant can add a new mood|
|Trigger | Click on the Add Mood Event button|
|Pre-condition | 1.particiant should have a active account |
||2. paticipant should log in his or her account |
|Post-condition| New mood event add to the mood event list|
| Basic Flow | 1.participant log in account |
||2. participant goes to main page |
||3. participant clicks Add Mood Event button |
||4. participant is taken to the add mood event |
||5. participant selects mood | 
||6. participant selects Trigger textView and enters their text | 
||7. participant selects social situation |
||8. participant chooses picture for mood |
||9. participant can add their current location | 
||10. participant can back to homepage |
| Exceptions |	Internet connection error|
| Related requirement | 01.05.01 |
 
Use Case 15: Edit Mood Event
 
|Name | Edit Mood Event |
| --- | --- |
|Primary Actor | participant |
|Goal | participant can edit a mood event |
|Trigger | participant Clicks on one of mood event in the list to edit mood|
|Pre-condition |  1.particiant should have a active account |
||2. paticipant should log in his or her account |
|Post-condition| Save edited mood event|
| Basic Flow | 1.participant log in account |
||2. participant goes to main page |
||3. participant clicka one of mood event in the list |
||4. participant can edit mood event for mood, Trigger, social situation, picture, location |
||5. participant can click save button |
||6. participant goes back to main  page |
| Exceptions |	Internet connection error|
|Related requirement | 01.06.01 |


Use Case 16: View Mood Event
 
|Name | View Mood Event |
| --- | --- |
|Primary Actor | participant |
|Goal | participant can view a mood event |
|Trigger | click profile button|
|Pre-condition | 1.particiant should have a active account |
||2. paticipant should log in his or her account |
|Post-condition| show mood event list|
| Basic Flow | 1.participant log in account |
||2. participant goes to main page |
||3. participant clicks profile |
||4. participant can click one mood event to see details and back |
||5. participant clicks back to go back to home page |
| Exceptions |	Internet connection error|
|Related requirement | 04.01.01 |



Use Case 17: Like other users' mood
 
|Name | Like other users' mood |
| --- | --- |
|Primary Actor | participant |
|Goal | participant tries to show own love and like to other users' moods |
|Trigger | click "like" button to show the love |
|Pre-condition | 1.participant must have logged in the account |
||2. participant must can view other users moods |
||3. participant should like other users' moods|
|Post-condition| user post like on other users' moods|
| Basic Flow | 1.participant log in account |
||2. participant goes to main page |
||3. participant clicks specific mood he or she like |  
||4. participant clicks the "like" button in the mood |
| Exceptions |	Internet connection error|
|Related requirement | "wow" |

