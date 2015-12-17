#### Resource URL
`GET /boards/{board_name}/threads/{thread_id}`

#### Description
  Gets thread by id and board name

#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | board name
| `string` | required | thread_id            | thread id


#### Example Request
```javascript
GET /boards/{board_name}/threads/{thread_id}
{
   // TODO
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```