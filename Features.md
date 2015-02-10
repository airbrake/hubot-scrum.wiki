#### No Scrum on weekends

#### Points
Each Time you send your scrum entry in you will get 10 points!
history and stats will always be available.

> **Idea** What if you lost a certain amount of points (1 or 2 points), 
if you miss a Weekday?

> ** Response** I don't want it to be negative since team members would already say stuff like "Damn I missed it!"

#### Streak Bonus
The more days in a row you fill out your scrum the better!
- 00-05 days in a row == 10 points per scrum
- 05-10 days in a row == 12 points per scrum
- 10-20 days in a row == 14 points per scrum
- 20-30 days in a row == 16 points per scrum

Still deciding if streaks should be reset each month...

###### Possible constants

``` coffeescript
POINTS_EARNED_PER_STREAK = 2
STREAK_UNIT_LENGTH = 5 # in days
MAX_STREAK_LENGTH = 14 # in days
```
    
#### Points Reset each Month
This makes things fair for new members and can prevent large gaps in points

> **OMG IDEA** Since the streaks will make it really hard to 
catch up to anyone we should have Seasons! So that each quarter
(or some static time ranges determined as better season delimiters) 
The winners would be announced and awarded as scrum title holder and
all the users points would be reset?
We could easily make it part of the scrum key, and really we could make it
team based and still single tenant on one redis instance as: 

``` coffeescript
teamname_season_date: {
  players: [
    id: {
      today: [],
      yesterday: [],
      blocked: [],
      # Cache columns for quick calculations and easy charting should we ever want to do that ;)
      points_season: 210,
      points_total: 20_223,
      current_streak_length: 6
    }
  ]
}
```

Since we can easily get all the users on a team we could just make the top level key: `teamname_season_date-userid` Then we can keep the above hash in that object and calculate the values for each user independently. Thoughts?

#### Overwrite Sent Entries
So you sent the wrong input huh?
You can overwrite the entry with something like:
```
scrum amend today "Improving Docs, @jpsilvashy PTAL airbrake-app/pulls/1133 , Deploying fix for pdf issue"
```

