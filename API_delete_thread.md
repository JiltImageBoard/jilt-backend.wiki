#### Resource URL
`DELETE /boards/{board_name}/threads/{thread_id}`

#### Description
  Deletes thread by thread id and board name 
  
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
DELETE /boards/test/threads/123
```

#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""  
}
```