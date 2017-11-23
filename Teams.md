# Team list
Get a list of all teams using `/teams/list`

This gives you an array of JSON objects containing the name and number of the teams. For example:
```
[{"name":"Merge Robotics","number":2706}]
```

# Team details
You can get more detailed info on a specific team with `/teams/show?team=TEAMNUMBER`, where `TEAMNUMBER` is the number of the team you want to get.

The team details gives you a single JSON object containing the name, number, OPR, and DPR of the specified team, as well as all comments and pictures tagged with that team. For example:
```
{"name":"Merge Robotics","number":2706,"opr":0,"dpr":0,"comments":[{"id":1,"created_at":"2017-11-15T20:12:19.000Z","updated_at":"2017-11-15T20:12:19.000Z","team_id":1,"body":"Test textoentuauht"}],"pictures":[]}
```