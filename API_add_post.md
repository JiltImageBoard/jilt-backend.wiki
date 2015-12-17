#### Resource URL
`POST /boards/:board_name/threads/:thread_id/posts`

#### Description
  Adds post to thread. Need at least one image or message.
  
#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | author name
| `string` | optional | message              | message
| `string` | optional | subject              | subject of the message
| `array`  | optional | imagtes              | post images





#### Example Request
```javascript
POST /boards/:board_name/threads/:thread_id/posts
{
   "board_name": "b",
   "thread_id": "123",
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```