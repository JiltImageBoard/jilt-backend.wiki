#### Resource URL
POST /boards/{board_name}/threads/{thread_id}/edit

#### Descriptio
  Edits thread if editor authorized or thread posted by editor

#### Resource information:  
  Requires authentication: optional  
  Response formats: `JSON`

#### Parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | username
| `string` | optional | tripcode             | tripcode
| `string` | optional | message              | thread message
| `string` | optional | subject              | thread subject
| `string` | optional | message              | thread message
| `array`  | optional | images               | thread images





#### Example Request
```javascript
POST /boards/{board_name}/threads/{thread_id}/edit
{
   "board_name": "b",
   "tripcode": "#",
   "message": "desu desu desu desu desu desu desu desu",
   "subject": "Desu thread",
   ""
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```