Note: Everything the server gives back is JSON, and it will never give back newlines. I just formatted the examples to make them easier to read
# Teams
## List
Get a list of all teams using `/teams/list`

This gives you an array of JSON objects containing the name and number of the teams. For example:
```
[
    {"name":"Merge Robotics","number":2706}
]
```

## Show
You can get more detailed info on a specific team with `/teams/show?team=TEAMNUMBER`, where `TEAMNUMBER` is the number of the team you want to get.

The team details gives you a single JSON object containing the name, number, OPR, and DPR of the specified team, as well as all comments and pictures tagged with that team. For example:
```
{
    "name":"Merge Robotics",
    "number":2706,
    "opr":0,
    "dpr":0,
    "comments":[
        {
            "body":"Test textoentuauht"
        }
    ],
    "pictures":[
        {
            "picture_type":"test",
            "taken_at":null,
            "link":"http://beancode.org/eastereggs/help.php"
        }
    ]
}
```

## Create comments
You can create a comment with `/comments/create?team=TEAMNUMBER&body=COMMENTTEXT`, where `TEAMNUMBER` is the team number of the team the comment is on, and `COMMENTTEXT` is the body of the comment. If the creation failed, it will return `null`, and if it succeeds it returns `success`

## Create pictures
You can create pictures with `/pictures/create?team=TEAMNUMBER&type=PICTURETYPE&link=PICTUREURL`, where `TEAMNUMBER` is the number of the team the picture is of, `PICTURETYPE` is the type of picture (just a string; it can be whatever you desire), and `PICTUREURL` is the URL to the picture. If the creation failed, it will return `null`, and if it succeeds, it will return `success`

# Competitions
## List
You can get a list of all the competitions in the database with `/competitions/list`. It will give you back an array of JSON objects containing only the names of the competitions. For example:
```
[
    {"name":"mmmmm"}
]
```

_Note: 'mmmmm' is not an actual competition_

## Show
Details of a competition can be fetched with `/competitions/show?competition=COMPETITIONNAME`, where `COMPETITIONNAME` is the name of the competition.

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
            "competition_id":1,
            "start_time":"2017-11-15T20:54:15.000Z",
            "match_number":1
        }
    ]
}
```

## Show matches
Details of a match can be retrieved with `/matches/show?competition=COMPETITIONNAME&match=MATCHNUMBER`, where `COMPETITIONNAME` is the name of the competition the match is in, and `MATCHNUMBER` is the match number. This returns a JSON object containing the teams in the match and the time the match started/starts, as well as all the events attached to that match (which contains the time (relative to the match start time) the event occurred, the team who did the event, the goal of the event, the time the event ended, and whether or not the event was a success). For example:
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
            "start_time":"2017-11-30T00:00:00.000Z",
            "end_time":"2017-11-30T00:00:00.000Z",
            "goal": "win",
            "extra": "some extra data",
            "team": 2706
        }
    ]
}
```