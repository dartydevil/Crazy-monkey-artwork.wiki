# API

Actions:
- User info. Priority: high
- New user. Priority: high
- Delete user. Priority: low
- Search places. Priority: high
- Scoreboard. Priority: medium
- Update user. Priority: high

## User info action
### Request
### Response (formatted)
```json
{
    "first_name": "Bob",
    "last_name": "Pepper",
    "uuid": "nf479wesptgh4j8",
    "achievements": ["blah blah", "blah blah blah"],
    "places":
    [
        {
            "country": "uk",
            "label": "Bob Street",
            "longitude": 3.1415,
            "latitude": 42.0,
            "uuid": "uk - 31415"
        }
    ]
}
```


## New user action
### Request
### Response (formatted)
```json
{
    "success": "true",
    "uuid": "nf479wesptgh4j8"
}
```

## Delete user action
### Request
### Response (formatted)
```json
{
    "success": "true"
}
```

## Search places action
### Request
### Response (formatted)
```json
{
    "places":
    [
        {
            "country": "uk",
            "label": "Bob Street",
            "longitude": 3.1415,
            "latitude": 42.0,
            "uuid": "uk - 31415"
        }
    ]
}
```

## Update user action
### Request
### Response (formatted)
```json
{
    "success": "true"
}
```