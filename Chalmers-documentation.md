## Chalmers
## Introduction
Report that provides an overview of the tasks and questionnaires scheduled during the month and the user level impact it will have on the platform.

## Tasks and questionnaires of the month
In this first graph you can see in general terms the questionnaires and tasks scheduled for the next 30 days.

## User impact
In the second graph you can see the impact of users that there will be in intervals of thirty minutes because of the questionnaires and tasks scheduled for the day. By default, when you enter the report, the impact of users on the current day is shown.

### How do you calculate the users?
* This user count only takes into account the students of the course, i.e. users with student role. 
* It does not take into account the course groups, so if the questionnaire or assignment is only for one group within the course, the report will count all the students.
* If several assignments or quizzes of the same course coincide in the same interval, the report only counts the students of the course once.

**Example**, we have 5 quizzes in the course (one for each group of the course, 15 students per group) and they will all be done between 10:00 and 10:15. The report will count 75 students and not 375.

This chart has a form where you can select the day to be displayed.

## Table - assignments and questionnaires
This is a downloadable table containing the information of all the assignments and quizzes of the platform for the next 30 days.

### What information does it contain?
* Questionnaire/task: these columns have a direct link to the activity.
* Full name of the course: has a direct link to the course to which the activity belongs.
* Teachers: lists the emails of all the users with the role of teacher.
* Start/end date: dates on which the activity is scheduled to start and end.
* Number of students: count of students participating in the course and therefore participating in the activity.
* Time limit: estimated duration of the quizzes as long as it is set in the quiz configuration.
	
## Configuration
This report has a configurable alert system, these are the options:
* Number of user: the total number of users in an interval from which an alert is required.
* Alert days: margin of days to receive the alert with respect to the start of the task/questionnaire.
* Reminder days: margin days to receive the second alert in case the peak number of users continues to occur.

The reminder can be deactivated by entering a 0 in its configuration field.

## Alerts
These are notifications to the Managers and administrators of the platform that indicate possible user peaks resulting from simultaneous questionnaires and/or tasks.
### What information does it give?
* On one side the alert indicates the day, time and number of users of the detected peak.
* Underneath, it will show a breakdown of the activities that make up the peak along with their link, the link to their course and the number of users that contribute to the peak.
* At the end of the message (in case the warning is active) a section will be shown indicating peaks that have not been solved.
