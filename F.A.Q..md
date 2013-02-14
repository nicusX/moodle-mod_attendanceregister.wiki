(This page is a work in progress)

### Could Attendance Register track the time spent by the users on a specific Activity or Resource?
No, it couldn't.
Attendance Register uses Moodle Logs for evaluating online sessions.
Using Logs it is not possible to reliably evaluate how long a User worked in a specific activity.

### I've just installed the Module and created a new instance in a Course already in use (i.e. with previous Student's activity), but no online Session appear. Anything wrong?
No. I've to wait the first Cron run for Online Sessions to be calculated.
Alternatively, you can force recalculation (but forced recalculation behavior could be changed in future versions).
