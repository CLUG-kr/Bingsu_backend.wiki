Welcome to the Bingsu_backend wiki!
This server provides api backend for Bingsu.

# API response format
Every api responses follow below json format. (Note that there's no comment in real response :D )
```js
{
    "success": true,
    "error": {"message": "Ding dong! an error is here!"}, // error is provided if success is false
    "result": { /* Write something here... */ } // result is provided if success is true
```

(... In progress)