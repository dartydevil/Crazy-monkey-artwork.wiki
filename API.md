## Actions
- User info. Priority: high
- New user. Priority: high
- Delete user. Priority: low
- Search places. Priority: high
- Scoreboard. Priority: medium
- Update user. Priority: high

## User info action
### Request
www.blah.blah/api?action=userinfo&id=thebob
### Response (formatted)
```json
{
    "success": true,
    "first_name": "Bob",
    "last_name": "Pepper",
    "achievements": ["blah blah", "blah blah blah"],
    "score": 57454892,
    "places":
    [
        {
            "country": "uk",
            "label": "Bob Street",
            "longitude": 3.1415,
            "latitude": 42.0,
            "id": "ukgrsgrsdxfhtr"
        }
    ]
}
```


## New user action
### Request
www.blah.blah/api?action=newuser&firstname=Bob&lastname=Pepper&id=thebob
### Response (formatted)
```json
{
    "success": true
}
```

## Delete user action
### Request
www.blah.blah/api?action=deleteuser&id=thebob
### Response (formatted)
```json
{
    "success": true
}
```

## Search places action
Finds places within a radius (in miles).
### Request
www.blah.blah/api?action=findplaces&longitude=3.1415&latitude=42.0&radius=1.0
### Response (formatted)
```json
{
    "success": true,
    "places":
    [
        {
            "country": "uk",
            "label": "Bob Street",
            "longitude": 3.1415,
            "latitude": 42.0,
            "id": "ukgrsgrsdxfhtr",
            "num_crimes": 31415
        }
    ]
}
```

## Scoreboard action
The number of returned users may be less than num.
## Request
www.blah.blah/api?action=scoreboard&num=2
### Response (formatted)
```json
{
    "success": true,
    "users": ["thebob", "the_user_with_a_lower_score_than_bob"]
}
```

## Update user action
### Request
www.blah.blah/api?action=updateuser&user=thebob&place=ukgrsgrsdxfhtr
### Response (formatted)
```json
{
    "success": true
}
```