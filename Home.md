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
## Group Chat
## Invitations
## Todo