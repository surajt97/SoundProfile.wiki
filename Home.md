# Sound Profile Management
### 20/03/2017
### V 0.1.0

### 1. Summary
The application consists of two major UI elements:
i. Main Screen
It displays the current timetable stored in the database and add button.
ii. Add slot Screen
It displays text fields that take inputs of day, start time and end time.













### Main Design Part:
UML Class Diagram:
![](https://github.com/surajt97/SoundProfile/blob/master/uml.png)

Data Flow Diagram:
		
![](https://github.com/surajt97/SoundProfile/blob/master/dfd.png)


### Low Level Design:
The application will run in background. It will continuously check the time with the database entries in order to change the sound profile to silent or to normal.


### 2. Questions:

	Q1: Does the application have an edit button?
        A: On long pressing the item on the list, user will get a pop-up menu to edit the time slot.

	Q2: Can you disable the application in case of a holiday?
	A: Yes. There is a toggle button that disables the application for that day.

	Q3: How will the application take input for a new time slot?	
	A: Press the '+' button on the screen. It will open a screen that contains the format to add the day, start time and end time for that slot.

	Q4: Does the application require a lot of memory space?
	A: Not much. This application consumes a negligible amount of space compared to the   RAM.

	Q5: Can we add multiple time slots for one day?
	A: Yes. This application supports that feature. Just add a time slot according to answer of Q3 and sound profile will be changed accordingly.

