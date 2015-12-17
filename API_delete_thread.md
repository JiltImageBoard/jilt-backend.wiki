#### Resource URL
`DELETE /boards/{board_name}/threads/{thread_id}`

#### Description
  Deletes thread by thread_id and board_name 
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | board_name           | board name
| `string` | optional | thread_id            | thread id





#### Example Request
```javascript
DELETE /boards/{board_name}/threads/{thread_id}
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