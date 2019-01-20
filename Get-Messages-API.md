## {url}/api/send-message

### Example

#### Request Header
Content-Type: application/json
 
#### Request Body
```json
{
    "take": 10,
    "skip": 0,
    "desc": true
}
```

#### Response Body
```json
{
    "responseCode": 200,
    "message": "Messages successfully taken!",
    "errors": null,
    "data": null
}
```