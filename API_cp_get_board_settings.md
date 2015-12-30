#### Resource URL
`GET /control-panel/boards/{id}/settings`

#### Description
  Gets board settings
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`  
  
#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `int`    | yes      | id                                | Id


#### Example Request
```javascript
GET /control-panel/boards/5/settings`
```
#### Example Result
```javascript
{
  "description": "A test board",
  "min_file_size": 1,
  "max_file_sze": 1000,
  "min_image_resolution": "1000x1000",
  "max_image_resolution": "5000x5000",
  "max_message_length": 300,
  "max_threads_on_page": 5,
  "max_board_pages": 100,
  "thread_max_posts": 500,
  "default_name": "Anon",
  "is_closed": 0
}
,
{
  "errorCode": 0,
  "errorMessage": ""  
}
```