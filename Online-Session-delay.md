User's Online Sessions appear with some delay.
This delay is due to two factors:
* Sessions are updated by Moodle Cron
* The last session of a User is not calculated until a given time passes after the last User's action 

This is not by mistake.
To avoid miscalculations and need to continuously updating session and aggregates (total times) while a user is online, new Sessions are created only when they are considered over for sure. 
A new Session cannot be considered over for sure until waiting some time after the last user's logged action (and after waiting the next cron run).

The exact rule is the following:

* An Online Session will not be calculated until all the following conditions met:

1. User's _Current Login_ (the last Login event recorded for the User) is older than Register's SessionTimeout

1. User's last Log entry, considering all Courses tracked by the Register, is older than SessionTimeout.

1. The first Cron run occurs

1. At least 5 mins passed since the last Session updates (if Cron is scheduled more frequently than 5 mins)
