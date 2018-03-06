## List teams
Get a list of all teams using `/teams/list.json`

This gives you an array of JSON objects containing the name and number of the teams. For example:
```
[
    {"name":"Merge Robotics","number":2706}
]
```

## Show team details
You can get more detailed info on a specific team with `/teams/show.json?team=TEAMNUMBER`, where `TEAMNUMBER` is the number of the team you want to get.

The team details gives you a single JSON object containing the name, number, OPR, and DPR of the specified team, as well as all comments and pictures tagged with that team. For example:
```
{
    "name":"Merge Robotics",
    "number":2706,
    "opr":null,
    "dpr":null,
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
    "key":"somekey"
}
```

## Create comments
You can create a comment with `/comments/create.json?team=TEAMNUMBER&body=COMMENTTEXT`, where `TEAMNUMBER` is the team number of the team the comment is on, and `COMMENTTEXT` is the body of the comment. If the creation failed, it will return `null`, and if it succeeds it returns `success`

## Link pictures
You can link pictures with `/pictures/create.json?team=TEAMNUMBER&type=PICTURETYPE&link=PICTUREURL`, where `TEAMNUMBER` is the number of the team the picture is of, `PICTURETYPE` is the type of picture (just a string; it can be whatever you desire), and `PICTUREURL` is the URL to the picture. If the creation failed, it will return `null`, and if it succeeds, it will return `success`