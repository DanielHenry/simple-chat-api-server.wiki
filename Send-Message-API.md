## [HTTP POST] {url}/api/send-message

#### Request Header
Content-Type: application/json

#### Request Parameter (in JSON)
| Parameter     | Type          | Required           | Description     |
| ------------- | ------------- | ------------------ | --------------- |
| messageText   | string (max 255 char)        | :heavy_check_mark: | message content |

#### Response Attribute (in JSON)
| Attribute     | Type          | Nullable | Description                  |
| ------------- | ------------- | -------- | ---------------------------- |
| responseCode  | integer       | :x:      | 200 - success, 400 - failure |
| message       | string        | :x:      | response's message. Message in here and messageText in request parameter are different|
| errors  | array of string     | :heavy_check_mark: | array of error messages |
| data  | array of object | :heavy_check_mark: | because of API response template, in this API, value of data must be null |


### Example

#### Request Header
Content-Type: application/json
 
#### Request Body
```json
{
    "messageText": "hi from Indonesia!"
}
```

#### Response Body
```json
{
    "responseCode": 200,
    "message": "Message sent!",
    "errors": null,
    "data": null
}
```