# Sound Profile Management 
## Software Requirements Specifications Document
### 13/03/2017
### Version: 1.0
## 1. Project Abstract

The main objective of the project is to devise a solution that takes care of user’s sound profiles automatically according to the input schedule provided by the user so that even if the user forgets to switch to silent profile, the app automatically switches the sound according to the schedule of user and when the meeting/class ends, restore the sound profile back to the original settings. Thus, the user has to no longer worry about changing the phone’s sound profile.

## 2. Document Revision History
Rev 1.0 13/03/2017

## 3. Customer

General customers are people working on a daily basis with fixed working schedule hours.
Specific customers are students.






## 4. Competitive Landscape
Competitors in this market are other android developers. Competition is based on the features of the application. The feature existing in our app providing edge over other existing apps is that the other apps allow switching audio profiles for only one set of input, whereas our app targets multiple inputs to accommodate the entire schedule of the week.

## 5. System Requirements
Android version 4.0 or above. 
Sufficient RAM and disk space for storing data.
SQLite database support.
GUI requirements: There should be a button to add a new time slot
		     A list that shows the current timetable
		     Weekdays should be displayed properly
		     There should be a button to toggle the functionality of the app
		     Time input should be done using clock widget
![](https://github.com/surajt97/SoundProfile/blob/master/SDC-phases/uc.png)


	Input timetable use case:
 User can input current time in the input slot to check whether the audio profile is changing at that moment
	Show current timetable use case: 
Check whether the input and displayed timetables match correctly
	Update timetable use case: 
Check whether the change is displayed correctly
	Change sound profile according to time: 
Check whether the change is made at the correct time
	