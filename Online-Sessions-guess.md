Sessions are somehow "guessed" using the Moodle Log entries.

### Why

Moodle Log record only User's actions (clicks on links or buttons), not the time spent by the User viewing a content (a page, a pdf, a video...).
So there is no way to know how long the User actually spend viewing a long content without any other action.

For example, we have a 20 minutes video in a Course.
Moodle records the action of the User opening the video and no other action for the following 20 minutes.

We have no way to know if the User had actually viewed the video or if he shut the browser off and returned after 20 minutes.

### The Rule

So the Register uses this rules to guess Online Sessions:

* When less time than _Session Timeout_ elapses between two consecutive Log entries of the same User, the User is considered to be continuously working online.
* When longer than _Session Timeout_ elapse (there could be days between two visits) the User is considered to have logged out ONE HALF the Session Timeout after the first Log entry, and than logged in again at the second.

Also, that a Register take account only of the Log entries related to the Tracked Courses (see below), not all the Log entries of the User.

### Session Timeout parameter

Session Timeout may be configured in each Attendance Register module instance.

Default is 30 mins. This is an average value usually good, even if overestimates a little the session's duration.

If the configured value is too short, real long sessions of work will break down in many shorter sessions.
On the opposite, if the value set is too long, the module will highly overestimate the sessions.

Please not that Session Timeout used by the Register **has nothing to do** with the Moodle's HTTP session length.