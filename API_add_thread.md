#### Resource URL
`POST /boards/{board_name}/threads`

#### Description
  Adds thread to specific board. Needs at least one image or text

#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Board name

#### Post parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | Author name
| `string` | optional | message              | Thread message
| `string` | optional | subject              | Thread subject
| `array`  | optional | images               | Thread images
| `bool`   | optional | is_chat              | Is chat?

#### Example Request
```javascript
POST /boards/{board_name}/threads 
{
   "board_name": "b",
   "message": "desu desu desu",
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