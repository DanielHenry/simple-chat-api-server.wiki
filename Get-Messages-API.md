## [HTTP POST] {url}/api/get-messages

#### Request Header
Content-Type: application/json

#### Request Parameter (in JSON)
| Parameter | Type          | Required           | Description     |
| --------- | ------------- | ------------------ | --------------- |
| take      | integer (max 2 digits)  | :heavy_check_mark: | Take n message. Similar with LIMIT keyword in MySQL |
| skip      | integer (max 10 digits) | :heavy_check_mark: | Skip k first messages from sorted messages. Similar with OFFSET keyword in MySQL |
| desc      | boolean (true or false) | :heavy_check_mark: | **true** -> sorted from latest messages first, **false** -> sorted from oldest messages first |

#### Response Attribute (in JSON)
| Attribute     | Type          | Nullable | Description                  |
| ------------- | ------------- | -------- | ---------------------------- |
| responseCode  | integer       | :x:      | 200 - success, 400 - failure |
| message       | string        | :x:      | response's message. Message in here and chat message text are different|
| errors  | array of string     | :heavy_check_mark: | array of error messages |
| data  | array of message object | :heavy_check_mark: | content of message object are below. Can be empty array. |
##### Message object
| Attribute     | Type               | Nullable | Description                  |
| ------------- | ------------------ | -------- | ---------------------------- |
| messageText   | string             | :x:      | message text content |
| timeDelivered | string (timestamp) | :x:      | message delivered time |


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