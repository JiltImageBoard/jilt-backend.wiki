#### Resource URL
`PUT /boards/{board_name}/threads/{thread_id}/posts/{post_num}`

#### Description
  Edits post if editor authorized or post is posted by editor.
  
#### Resource information:  
  Requires authentication: optional  
  Response formats: `JSON`

#### Url parameters
| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Board name
| `int`    | required | thread_id            | Thread id
| `int`    | required | post_num             | Post number

#### Put parameters
| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | Poster name
| `string` | optional | message              | Message
| `string` | optional | subject              | Subject
| `array`  | optional | images               | Images


#### Example Request
```javascript
PUT /boards/test/threads/123/posts/55
{
  "name": "Anon",
  "message": "Edited message",
  "subject": "Edited subject"
  "imges": []
}
```

#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""  
}
```