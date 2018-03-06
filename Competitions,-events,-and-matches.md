## List competitions
You can get a list of all the competitions in the database with `/competitions/list.json`. It will give you back an array of JSON objects containing only the names of the competitions. For example:
```
[
    {"key":"somekey","name":"somename"}
]
```

## Show competition details
Details of a competition can be fetched with `/competitions/show.json?competition=COMPETITIONKEY`, where `COMPETITIONKEY` is the key for the competition.

This returns a JSON object containing the name and location of the competition, as well as the teams going to the competition and the matches in the competition. For example:
```
{
    "name":"mmmmm",
    "location":"MMMMMMM",
    "teams":[],
    "matches":[
        {
            "blue1":2706,
            "blue2":2706,
            "blue3":2706,
            "red1":2706,
            "red2":2706,
            "red3":2706,
            "competition_key":"somekey",
            "start_time":"2017-11-15T20:54:15.000Z",
            "match_number":1
            "key":"somekey"
        }
    ]
}
```

## Show matches
Details of a match can be retrieved with `/matches/show.json?competition=COMPETITIONKEY&match=MATCHKEY`, where `COMPETITIONKEY` is the key for the competition the match is in, and `MATCHKEY` is key for the match. This returns a JSON object containing the teams in the match and the time the match started/starts, as well as all the events attached to that match (which contains the time in seconds (relative to the match start time) the event occurred, the team who did the event, the goal of the event, the time the event ended, and whether or not the event was a success). For example:
```
{
    "blue1":null,
    "blue2":null,
    "blue3":null,
    "red1":null,
    "red2":null,
    "red3":null,
    "start_time":"2017-11-29T20:44:08.000Z",
    "match_number":1,
    "events":[
        {
            "success":true,
            "start_time":"0",
            "end_time":"1",
            "goal": "win",
            "extra": "some extra data",
            "team": {
                "number": 2706
            }
        }
    ]
}
```

## Adding events
An event can be added to a match with `/events/create.json?match=MATCHKEY&team=TEAMNUMBER&goal=GOAL&success=SUCCESS&start=STARTTIME&end=ENDTIME&extra=EXTRA`, where `MATCHKEY` is the key for the match being added to, `TEAMNUMBER` is the number of the team who performed the event, `GOAL` is the action the team was trying to perform, `SUCCESS` is whether or not they succeeded, `STARTTIME` is the time the event started, where `0` is the start of the match, `ENDTIME` is the time the event ended, where `0` is the start of the match, and `EXTRA` is any extra data attached to the event