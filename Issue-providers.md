# Jira

When you are getting issue information from jira using API like `/rest/api/2/search?jql=` the next fields are returned in response:

Jira native timetracking fields

Field | Description
------------ | -------------
timespent    | Time spent on the task. It is "Logged" field on the image below.
timeestimate    |
timeoriginalestimate    | It is "Estimated" field on the image below.
aggregatetimeestimate    |
aggregatetimeoriginalestimate    | The sum of original estimates of child issues

[[https://github.com/asemidotsky/Team-Dashboard/blob/master/docs/img/jira-time-tracking-widget.png|alt=Jira time tracking example]]