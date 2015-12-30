#### Resource URL
`PUT /control-panel /boards/{id}/settings`

#### Description
  Edits board settings
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`  
  
#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `int`    | yes      | id                                | Id

#### Put parameters
| type     | required           | name                 | description      
|----------|--------------------|----------------------|-------------
| `string` | optional           | name                 | Name of new board
| `string` | optional           | description          | Description of a new board
| `int`    | optional           | min_file_size        | Min file size in bytes
| `int`    | optional           | max_file_size        | Max file size in bytes 
| `string` | optional           | min_image_resolution | Min image resolution in format {width}x{height}
| `string` | optional           | max_image_resolution | Max image resolution in format {width}x{height}
| `int`    | optional           | max_message_length   | Max count of chars for message 
| `int`    | optional           | max_threads_on_page  | Max number of threads that board page can contain
| `int`    | optional           | max_board_pages      | Max number of pages that board can contain
| `string` | optional           | thread_max_posts     | Max count of posts that thread on that board can contain
| `string` | optional           | default_name         | Default name
| `bool`   | optional           | is_closed            | Is board closed


#### Example Request
```javascript
PUT /control-panel/boards/5/settings`
{
  "name": "test",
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
#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""  
}
```