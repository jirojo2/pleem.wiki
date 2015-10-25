# API JSON  
## Auth  
```json
GET /api/v1/auth/user

// Not logged in
{} 

// Logged in
{
    "id": "3",
    "email": "participant@test.pleem.local",
    "admin": "0",
    "created_at": "2015-10-18 17:04:43",
    "updated_at": "2015-10-18 19:13:49",
    "first_name": "xJDJNnPDCw",
    "last_name": "7j2qpilkos",
    "birthdate": "1981-09-03",
    "sex": "m"
}

```

```json
POST /api/v1/auth/login
{"email": "participant@test.pleem.local", "password": "secret"}

{
    "id": "3",
    "email": "participant@test.pleem.local",
    "admin": "0",
    "created_at": "2015-10-18 17:04:43",
    "updated_at": "2015-10-18 19:13:49",
    "first_name": "xJDJNnPDCw",
    "last_name": "7j2qpilkos",
    "birthdate": "1981-09-03",
    "sex": "m"
}

```

## Group  
```json
GET /api/v1/event/:eventId/group

[{
    "id": "1",
    "event_id": "1",
    "name": "Jury",
    "created_at": "-0001-11-30 00:00:00",
    "updated_at": "-0001-11-30 00:00:00"
}, {
    "id": "2",
    "event_id": "1",
    "name": "First Team",
    "created_at": "-0001-11-30 00:00:00",
    "updated_at": "-0001-11-30 00:00:00"
}, {
    "id": "3",
    "event_id": "1",
    "name": "Second Team",
    "created_at": "-0001-11-30 00:00:00",
    "updated_at": "-0001-11-30 00:00:00"
}]
```

```json
GET /api/v1/event/:eventId/group/:groupId

{
    "id": "2",
    "event_id": "1",
    "name": "First Team",
    "created_at": "2015-10-18 17:04:43",
    "updated_at": "2015-10-18 17:04:43",
    "members": [{
        "id": "3",
        "email": "participant@test.pleem.local",
        "admin": "0",
        "created_at": "2015-10-18 17:04:43",
        "updated_at": "2015-10-18 19:13:49",
        "first_name": "xJDJNnPDCw",
        "last_name": "7j2qpilkos",
        "birthdate": "1981-09-03",
        "sex": "m",
        "pivot": {
            "group_id": "2",
            "member_id": "3",
            "role": "participant"
        }
    }, {
        "id": "4",
        "email": "OaY6W4GqYK@test.pleem.local",
        "admin": "0",
        "created_at": "2015-10-18 17:04:43",
        "updated_at": "2015-10-18 17:04:43",
        "first_name": "16S8WpUPX3",
        "last_name": "7jHSHdezXa",
        "birthdate": "1993-12-03",
        "sex": "m",
        "pivot": {
            "group_id": "2",
            "member_id": "4",
            "role": "participant"
        }
    }],
    "scores": []
}

```
