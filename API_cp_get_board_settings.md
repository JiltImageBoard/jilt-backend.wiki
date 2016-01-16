#### Resource URL
`GET boards/{name}`

#### Description
  Gets board settings
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`  
  
#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `int`    | yes      | name                              | Name of board


#### Example Request
```javascript
GET /control-panel/boards/test
```
#### Example Result
```javascript
{
  "name": "b",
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
  "is_closed": false
}
```