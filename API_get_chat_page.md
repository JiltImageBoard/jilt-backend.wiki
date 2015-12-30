#### Resource URL
`GET /boards/{board_name}/threads/{thread_id}/pages/{page_num}`

#### Description
  Gets posts from chat page by it's number, thread id and board name

#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Url parameters
| type     | required  | name                 | description      
|----------|-----------|----------------------|-------------
| `string` | required  | board_name           | Board name
| `string` | required  | thread_id            | Chat id
| `string` | default:1 | page_num             | Chat page


#### Example Request
```javascript
`GET /boards/{board_name}/threads/5/pages/10`
```

#### Example Result
```javascript
//TODO
```