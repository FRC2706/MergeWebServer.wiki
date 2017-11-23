# Competitions list

You can get a list of all the competitions in the database with `/competitions/list`. It will give you back an array of JSON objects containing only the names of the competitions. For example:
```
[{"name":"mmmmm"}]
```

_Note: 'mmmmm' is not an actual competition_

# Competition details

Details of a competition can be gotted with `/competitions/show?cometetion=COMPETITIONNAME`, where `COMPETITIONNAME` is the name of the competition.

This returns a JSON object containing the name and location of the competition, as well as the teams going to the competition and the matches in the competition. For example:
```
{"name":"mmmmm","location":"MMMMMMM","teams":[],"matches":[{"id":1,"created_at":"2017-11-15T20:54:15.000Z","updated_at":"2017-11-15T20:54:15.000Z","blue1":2706,"blue2":2706,"blue3":2706,"red1":2706,"red2":2706,"red3":2706,"competition_id":1,"start_time":"2017-11-15T20:54:15.000Z","match_number":1}]}
```