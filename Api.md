# Application Programming Interface (API)

## Response formats

### Success response
```json
{
    "success": true,
    "error": null,
    "data": {
        "id": "1024",
        "name": "John Doe"
    },
}
```

### Errror response
```json
{
    "success": false,
    "error": {
        "code": 401,
        "message": "Login Required",
        "description": "You need to login to access this resource."
    },
    "data": null,
}
```