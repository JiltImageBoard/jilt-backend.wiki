#### Resource URL
`PUT /boards/{board_name}/threads/{thread_id}`

#### Description
  Edits thread if editor authorized or thread is posted by editor.

#### Resource information:  
  Requires authentication: optional  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Board name
| `int`    | required | thread_id            | Thread id

#### Put parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | Author name
| `string` | optional | subject              | Thread subject
| `string` | optional | message              | Thread message
| `array`  | optional | images               | Thread images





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