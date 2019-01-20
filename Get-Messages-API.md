## {url}/api/get-messages

### Example

#### Request Header
Content-Type: application/json
 
#### Request Body
```json
{
    "take": 2,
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
    "data": [
        {
            "messageText": "hello world hehe!",
            "timeDelivered": "2019-01-20 12:05:11"
        },
        {
            "messageText": "hi from Indonesia!",
            "timeDelivered": "2019-01-20 10:10:12"
        }
    ]
}
```