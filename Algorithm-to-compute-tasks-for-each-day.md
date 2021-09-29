Terminology used in aPAS:
Unscheduled Events: The events which have a deadline but its start date is generally not useful for example Income tax filing for most people only deadline is something that matters :p.


## Scenario
As per agile methodology aPAS follows sprint based model, where each sprint is of 7 days from Monday to Sunday. User is supposed to add all his unscheduled events on the first day of sprint. Let's say today is monday and below events are in my unshceduled events:
1. SE project | Thursday -> need to spend 6 more hours before submission
2. Leetcode practice | Sunday -> need to spend 6 hours in this week
3. Apply for internships | Sunday -> need to spend 3 hours in this week
4. Read CLRS book | Sunday -> need to spend 10 hours in this week

Let's say my each day working time is 10 hours(excluding sleeping, daily chores etc)
In my Google Calendar already let's say I have few scheduled events(part of working hours) as below:
1. Monday -> 3 hours classes + 1 hour Professor discussion + 1 hour coding test = 5 hours booked
2. Tuesday -> 1 hour classes + 3 hours job = 4 hours booked
3. Wednesday -> All free = 0 Hours booked
4. Thursday -> 4 hours Surplus sale + 3 hours classes = 7 hours booked
5. Friday -> 3 hours job + 2 hours quiz = 5 hours booked
6. Saturday-> 7 hours Conference = 7 hours booked
7. Sunday -> All free = 0 hours booked

Total available hours in one working week = 70 hours
Total scheduled events time = 28 hours
Total unscheduled events time = 25 hours

## Algorithm
1. First aPAS will collect list of all events from your calendar and compute available bandwidth for each day.
2. The available bandwidth for each day(for above scenario) is 5:6:10:3:5:3:10 ratio.
...updating

