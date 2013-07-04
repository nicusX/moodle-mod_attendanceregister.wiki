(This page is a work in progress)

### Could Attendance Register track the time spent by the users on a specific Activity or Resource?
No, it couldn't.
Attendance Register uses Moodle Logs for evaluating online sessions.
Using Logs it is not possible to reliably evaluate how long a User worked in a specific activity.

### I've just installed the Module and created an instance in a Course, but it shows no online Session
Before thinking about errors, consider that:

1. An Attendance Register instance, by default, only tracks activity in the **same Course**, not at site level. ([see Tracked Courses](../wiki#tracked-courses))

1. It tracks only activity of Students of the same course: Users with Student role in the Course the module instance is. ([see Tracked Users](../wiki#tracked-users))

1. Online Session are detected with a delay, after a time of User's inactivity [Online-Session-delay](Online-Session-delay)

1. Online Session are calculated by Cron. No online Session will show before the next Cron run, regardless of the time elapsed since the last activity of the User. 


### I've just installed the Module and created a new instance in a Course already in use (i.e. with previous Student's activity), but no online Session appear
No. I've to wait the first Cron run for Online Sessions to be calculated.
Alternatively, you can force recalculation (but forced recalculation behavior could be changed in future versions).

### Why the online recorded time by a "Category" mode Register doesn't match the sum of the time recorded by all "Course" mode Register instances I put in all Courses of the Category?
This is a natural effect of the way the online time is estimated. 

You have to understand the way the online time is estimated. 
There is no way to calculate exactly the time spent by a User on every resource on Moodle.
Moodle records User's interaction (i.e. clicks one some button or link...) in its Log.
Attendance Register try to guess online Sessions based on Moodle's Log Entries.

The Attendance register consider the User as "online" between two consecutive interaction (i.e. Log Entries), if the time between them is less than the configured Session Timeout (of the Register instance).

The Register's Mode setting determines the Log Entries it considers for calculating.
In "Course mode" a Register evaluate only Log Entries related to the Course the Register is in.

Imagine this scenario: 
You have 2 Course, "A" and "B", in a Category "X"
You put a "course mode" Register in each Course. Both with same Session Timeout setting (say 10 mins).
A User logs in and works for 1 hours, going back an forth between courses A and B; never stopping more than 10 mins in one of them.
The two Register instances will record online sessions of about 1 hour that mostly overlaps.
If you sum the total time recorded by the 2 Register you are going to say that the user spend about 2 hours online, but this is not true.
Now put another Register instance, either in Course A or B, and set as "Category mode" (same Session Timeout).
The Category-mode register will estimate for the same User about 1 hour of online time: this is the correct data.
