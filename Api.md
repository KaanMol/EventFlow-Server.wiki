# Response formats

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

### Error response
```json
{
    "success": false,
    "error": {
        "code": 401,
        "message": "Login Required",
    },
    "data": null,
}
```