#### Resource URL
`POST /boards/{board_name}/threads/{thread_id}/posts`

#### Description
  Adds post to thread. Need at least one image or message.
  
#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Author name
| `int`    | required | thread_id            | Thread id

#### Post parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | Author name
| `string` | optional | message              | Message
| `string` | optional | subject              | Subject of the message
| `array`  | optional | images               | Images





#### Example Request
```javascript
POST /boards/{board_name}/threads/{thread_id}/posts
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