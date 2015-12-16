#### Resource URL
POST /boards/[board_name]/threads 

#### Description
  Adds thread to specific board. Needs at least one image or text

#### Resource information:  
  Requires authentication: no  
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
POST /boards/{board_name}/threads 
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