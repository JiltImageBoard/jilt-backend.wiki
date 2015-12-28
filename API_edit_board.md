#### Resource URL
`PUT /boards/{board_name}`

#### Description
  Edits board settings

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Url parameters
| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | required | board_name           | Board name

#### Put parameters
| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | optional | name                 | New board name
| `string` | optional | description          | New board description
| `int`    | optional | max_board_pages      | Max number of pages that board can contain
| `int`    | optional | max_threads_on_page  | Max number of threads that board page can contain
| `int`    | optional | min_file_size        | Min file size in bytes
| `int`    | optional | max_file_size        | Max file size in bytes 
| `string` | optional | min_image_resolution | Min image resolution in format {width}x{height}
| `string` | optional | max_image_resolution | Max image resolution in format {width}x{height}
| `int`    | optional | max_message_length   | Max count of chars for message 
| `string` | optional | thread_max_posts     | Max count of posts that thread on that board can contain


#### Example Request
```javascript
PUT /boards/test
{
  "name": "test",
  "description": "Test board",
  "max_board_pages": 100,
  "max_threads_on_page": 5,
  "min_file_size": 1,
  "max_file_size": 1000,
  "min_image_resolution": "5000x5000",
  "max_image_resolution": "5000x5000",
  "max_message_length": "300",
  "thread_max_posts": 501
}
```

#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""
}
```