# Matches list

To get a list of matches from a given competition, use `/matches/list?competition=COMPETITIONNAME`, although do note that this functionality is exactly the same as [Competition Details](https://github.com/FRC2706/MergeWebServer/wiki/Competitions#competition-details)

# Match details

Using `/matches/list?competition=COMPETITIONNAME&match=MATCHNUMBER` to get detailed info on a match, where `COMPETITIONNAME` is the name of the competition and `MATCHNUMBER` is the match number

This returns a JSON object containing each team in the match, the start time, the match number, and all the events that happened in that match. For example:
```
{"blue1":2706,"blue2":2706,"blue3":2706,"red1":2706,"red2":2706,"red3":2706,"start_time":"2017-11-15T20:54:15.000Z","match_number":1,"events":[]}
```
Remember, this returns **all** the events in that match, and so the object could be very large