This server application provides api backend for Bingsu.

# API Format
## Request
Every api request must be json.
## Response
Every api responses follow below json format. (Note that there's no comment in real response :D )
```js
{
    "success": true,
    "error": {"message": "Ding dong! an error is here!"}, // error is provided if success is false
    "result": { /* Write something here... */ } // result is provided if success is true
```

(... In progress)
## Authentication
Every apis, except login api, require authentication. There're two methods to authenticate:
1. Use `Authorization` Header. example: `Authorization: Bearer abcdefg....`
1. Use `token` Cookie. example: `token=abcdefg...`

# API
API documentation is in progress...
## Authentication
### POST `/auth/login`
#### Request body
|name|description|
|----|-----------|
|id|CAU poratl id|
|password|CAU portal password|
|setCookies|(optional) sets `token` cookie if true|
#### Request example
```
{"id":"example","password":"passw0rd"}
```
#### Response
|name|description|
|----|-----------|
|token|JWT token|
#### Response example
```
{"success": true, "result": { "token": "abcd..." } }
```
## Team
### GET `/team`
gets team list which user belongs to
#### Response example
```
{"success":true,"result":[{"id":1,"name":"Marketing research"},{"id":2,"name":"Capstone design"}]}
```
### POST `/team`
creates team.
#### Request body
|name|description|
|----|-----------|
|name|team name|
#### Request example
```
{"name":"Marketing research"}
```
#### Response
Returns only team id.
#### Response example
```
{"success": true, "result": 3}
```
### GET `/team/:teamId/available_times`
gets available time. `:teamId` means team id.
#### Response
(Sorry for my bad English)

result is an array, having seven arrays (a.k.a day array). child arrays have 144 boolean values (a.k.a time block).
Index of day array means day of the week, starting from monday. For example, 1 means tuesday, and 2 means wednesday.
Timeblock means 10 minutes. if time block is true, it means it's free time. if it's false, it means it's busy.
For example, if result[1][2] is false, 00:20~00:30 on Tuesday is busy.

### GET `/team/:teamId/available_times`
gets meeting list. `:teamId` means team id.
#### Response
(Sorry for my bad English)

result is an array, having seven arrays (a.k.a day array). child arrays have 144 boolean values (a.k.a time block).
Index of day array means day of the week, starting from monday. For example, 1 means tuesday, and 2 means wednesday.
Timeblock means 10 minutes. if time block is true, it means it's free time. if it's false, it means it's busy.
For example, if result[1][2] is false, 00:20~00:30 on Tuesday is busy.

### GET `/team/:teamId/meetings`
### POST `/team/:teamId/meetings/create`
### GET `/team/:teamId/invite/:student_id`
## Group Chat
### GET `/chat/:teamId/mark_as_read`
### GET `/chat/:teamId/get`
### POST `/chat/:teamId/send`
## Invitations
### GET `/invitations`
### GET `/invitations/accept/:inviteId`
### GET `/invitations/deny/:inviteId`
## Todo
### GET `/todo/`
### GET `/todo/toggle/:todoId`
### POST `/todo/create`