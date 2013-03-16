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
