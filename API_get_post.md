#### Resource URL
`GET /boards/{board_name}/threads/{thread_id}/posts/{post_num}`

#### Description
  Gets post by board name, thread id and post number
  
#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Author name
| `int`    | required | thread_id            | Thread id
| `int`    | required | post_num             | Post number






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