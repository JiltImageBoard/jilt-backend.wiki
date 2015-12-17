#### Resource URL
`PUT /boards/{board_name}/threads/{thread_id}/posts/{post_num}`

#### Description
  Edits post by board name, thread id and post number if this post added by editor, or editor has rights for it.
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Author name
| `int`    | required | thread_id            | Thread id
| `int`    | required | post_num             | Post number

#### Put parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | Author name
| `string` | optional | message              | Message
| `string` | optional | subject              | Subject of the message
| `array`  | optional | images               | Images





#### Example Request
```javascript
POST /boards/:board_name/threads/:thread_id/posts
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