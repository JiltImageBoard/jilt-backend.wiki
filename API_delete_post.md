#### Resource URL
`DELETE /boards/{board_name}/threads/{thread_id}/posts/{post_num}`

#### Description
  Deletes post if it's added by user or he has rights for it.
  
#### Resource information:  
  Requires authentication: yes
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Author name
| `int`    | required | thread_id            | Thread id
| `int`    | required | post number          | Post number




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