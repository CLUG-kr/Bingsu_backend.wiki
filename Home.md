Welcome to the Bingsu_backend wiki!
This server provides api backend for Bingsu.

# API response format
Every api responses follow below format
```json
{
    "success": true,
    "error": {"message": "Ding dong! an error is here!"}, // error is provided if success is false
    "result": { /* Write something here... */ } // result is provided if success is true
```

(... In progress)