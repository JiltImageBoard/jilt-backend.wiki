#### Resource URL
`DELETE /boards/{board_name}/threads/{thread_id}/posts/{post_num}`

#### Description
  Deletes post
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Url parameters
| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Board name
| `int`    | required | thread_id            | Thread id
| `int`    | required | post_num             | Post number


#### Example Request
```javascript
DELETE /boards/test/threads/123/posts/55
```

#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""  
}
```